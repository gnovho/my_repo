---
layout: post
title: "Automating School Scheduling: From 7 Hours to 45 Minutes with Constraint Programming"
date: 2025-11-05 11:00:00 -0000
categories: optimization algorithms
---

At Manabie, creating timetables for learning centers was a painful manual process. Every 1.5 months, operations staff spent 7 hours juggling teacher availability, student schedules, room allocations, and curriculum requirements. Here's how we automated it with constraint programming, reducing scheduling time by 85%.

## The Problem

**Manual Process Pain Points**:
- 7 hours per scheduling run
- Error-prone manual assignments
- Difficult to optimize for preferences
- No visibility into constraints violations
- Required specialized knowledge

**Constraints**:
- Teacher availability and qualifications
- Student course requirements
- Room capacity and equipment
- Time slot preferences
- Minimum/maximum class sizes
- Break time requirements

## Solution: Constraint Programming

We chose constraint programming (CP) over traditional optimization because:

1. **Declarative**: Define what you want, not how to find it
2. **Expressive**: Natural way to model complex rules
3. **Efficient**: CP solvers are optimized for scheduling problems

### Technology Stack

- **OR-Tools** (Google's optimization library)
- **Python** for business logic
- **PostgreSQL** for data storage
- **React** frontend for user interface
- **Kubernetes** for deployment

## Implementation

### 1. Define Decision Variables

```python
from ortools.sat.python import cp_model

model = cp_model.CpModel()

# Decision variables: teacher-course-timeslot assignments
assignments = {}
for teacher in teachers:
    for course in courses:
        for timeslot in timeslots:
            assignments[(teacher, course, timeslot)] = model.NewBoolVar(
                f'assign_{teacher}_{course}_{timeslot}'
            )
```

### 2. Add Hard Constraints

These MUST be satisfied:

```python
# Constraint: Each course must be assigned exactly once
for course in courses:
    model.Add(
        sum(assignments[(t, course, ts)]
            for t in teachers
            for ts in timeslots) == 1
    )

# Constraint: Teacher can only teach one class at a time
for teacher in teachers:
    for timeslot in timeslots:
        model.Add(
            sum(assignments[(teacher, c, timeslot)]
                for c in courses) <= 1
        )

# Constraint: Teacher must be qualified for course
for (teacher, course, timeslot), var in assignments.items():
    if course not in teacher.qualifications:
        model.Add(var == 0)

# Constraint: Room capacity
for room in rooms:
    for timeslot in timeslots:
        model.Add(
            sum(course.num_students
                for (t, c, ts), var in assignments.items()
                if ts == timeslot and c.room == room) <= room.capacity
        )
```

### 3. Add Soft Constraints (Preferences)

We model preferences as weighted objectives:

```python
# Objective: Minimize teacher preference violations
preference_violations = []

for (teacher, course, timeslot), var in assignments.items():
    if timeslot not in teacher.preferred_times:
        # Weight: 10 = strong preference
        preference_violations.append(var * 10)

# Objective: Maximize consecutive classes (reduce transitions)
consecutive_bonus = []
for teacher in teachers:
    for day in days:
        for hour in range(len(hours) - 1):
            # Bonus if teacher has consecutive classes
            var1 = assignments.get((teacher, course1, (day, hour)))
            var2 = assignments.get((teacher, course2, (day, hour + 1)))
            if var1 and var2:
                consecutive = model.NewBoolVar('consecutive')
                model.Add(consecutive == 1).OnlyEnforceIf([var1, var2])
                consecutive_bonus.append(consecutive * 5)

# Combined objective
model.Minimize(sum(preference_violations) - sum(consecutive_bonus))
```

### 4. Solve and Export

```python
solver = cp_model.CpSolver()
solver.parameters.max_time_in_seconds = 300  # 5 minute timeout

status = solver.Solve(model)

if status == cp_model.OPTIMAL or status == cp_model.FEASIBLE:
    schedule = []
    for (teacher, course, timeslot), var in assignments.items():
        if solver.Value(var) == 1:
            schedule.append({
                'teacher': teacher.name,
                'course': course.name,
                'timeslot': timeslot,
                'room': course.room
            })

    export_to_csv(schedule)
else:
    print("No feasible solution found!")
```

## DevOps & Cost Optimization

To keep costs at ~$1 per schedule:

### Serverless Deployment

```python
# Cloud Function trigger
@functions_framework.http
def schedule_generator(request):
    # Load data from PostgreSQL
    data = load_scheduling_data()

    # Run optimization
    schedule = generate_schedule(data)

    # Save results
    save_schedule(schedule)

    return {'status': 'success', 'schedule_id': schedule.id}
```

### Resource Configuration

```yaml
runtime: python39
instance_class: F4  # High-memory instance
timeout: 600s
memory: 2GB
```

### Caching Strategy

```python
# Cache constraint model template
@lru_cache(maxsize=1)
def get_constraint_template():
    # Build reusable constraint structure
    return template

# Only rebuild when data changes
def generate_schedule(data):
    template = get_constraint_template()
    model = template.clone()
    # Add instance-specific constraints
    populate_model(model, data)
    return solve(model)
```

## User Interface

Built a React frontend for non-technical users:

```jsx
function ScheduleGenerator() {
  const [loading, setLoading] = useState(false);
  const [schedule, setSchedule] = useState(null);

  const handleGenerate = async () => {
    setLoading(true);
    const response = await fetch('/api/generate-schedule', {
      method: 'POST',
      body: JSON.stringify(constraints)
    });
    const result = await response.json();
    setSchedule(result.schedule);
    setLoading(false);
  };

  return (
    <div>
      <ConstraintEditor />
      <Button onClick={handleGenerate}>
        Generate Schedule
      </Button>
      {loading && <Spinner />}
      {schedule && <ScheduleViewer data={schedule} />}
    </div>
  );
}
```

## The Results

**Performance**:
- **Time**: 7 hours → 45 minutes (85% reduction)
- **Cost**: ~$1 per schedule
- **Quality**: Better optimization than manual assignments
- **Adoption**: 100% of centers use automated scheduling

**User Feedback**:
- "Saved hours of tedious work"
- "Catches conflicts we used to miss"
- "Easy to adjust and re-run"

## Key Learnings

### 1. Model the Real Problem

Don't oversimplify. Include all important constraints, even if they seem complex.

### 2. Tune Solver Parameters

```python
solver.parameters.num_search_workers = 8  # Parallel search
solver.parameters.log_search_progress = True  # Debugging
solver.parameters.max_time_in_seconds = 300  # Don't run forever
```

### 3. Provide Escape Hatches

Sometimes the solver can't find a solution. Allow manual overrides:

```python
if status != cp_model.OPTIMAL:
    # Relax some soft constraints
    relaxed_model = relax_preferences(model)
    status = solver.Solve(relaxed_model)
```

### 4. Visualize the Schedule

A good UI makes adoption easy. Show:
- Conflict warnings
- Preference violations
- Room utilization
- Teacher workload distribution

## What's Next

Future improvements:
- Machine learning to predict better initial assignments
- Multi-objective optimization (fairness, efficiency, etc.)
- What-if scenario analysis
- Integration with teacher time-off requests

Constraint programming is powerful for complex scheduling. Start with clear constraints, iterate on the model, and optimize for real-world usage patterns.

---

**Tools Used**: OR-Tools, Python, PostgreSQL, React, Kubernetes, Google Cloud Functions
