<template>
  <nav class="navbar navbar-dark bg-dark mb-4">
  <div class="container-fluid">

    <span class="navbar-brand">
      ModernTech Solutions HR System
    </span>

  </div>
</nav>
  <div class="container py-4">

    <h1 class="text-center mb-4">
      ModernTech Solutions HR System
    </h1>

    <div class="row mb-4">

      <div class="col-md-3 mb-3">
        <div class="card text-center bg-primary text-white">
          <div class="card-body">
            <h5>Total Employees</h5>
            <h2>{{ employees.length }}</h2>
          </div>
        </div>
      </div>

      <div class="col-md-3 mb-3">
        <div class="card text-center bg-success text-white">
          <div class="card-body">
            <h5>Present</h5>
            <h2>{{ presentCount }}</h2>
          </div>
        </div>
      </div>

      <div class="col-md-3 mb-3">
        <div class="card text-center bg-warning text-dark">
          <div class="card-body">
            <h5>On Leave</h5>
            <h2>{{ leaveCount }}</h2>
          </div>
        </div>
      </div>

      <div class="col-md-3 mb-3">
        <div class="card text-center bg-danger text-white">
          <div class="card-body">
            <h5>Absent</h5>
            <h2>{{ absentCount }}</h2>
          </div>
        </div>
      </div>

    </div>
<div class="card mb-4">
  <div class="card-header">
    Add Employee
  </div>

  <div class="card-body">

    <div class="row">

      <div class="col-md-3">
        <input
          class="form-control"
          placeholder="Employee Name"
          v-model="newEmployee.name"
        >
      </div>

      <div class="col-md-3">
        <input
          class="form-control"
          placeholder="Department"
          v-model="newEmployee.department"
        >
      </div>

      <div class="col-md-2">
        <input
          type="number"
          class="form-control"
          placeholder="Salary"
          v-model="newEmployee.salary"
        >
      </div>

      <div class="col-md-2">
        <select
          class="form-control"
          v-model="newEmployee.attendance"
        >
          <option>Present</option>
          <option>Leave</option>
          <option>Absent</option>
        </select>
      </div>

      <div class="col-md-2">
        <button
          class="btn btn-success w-100"
          @click="addEmployee"
        >
          Add
        </button>
      </div>

    </div>

  </div>
</div>
    <div class="card">
      <div class="card-header">
        Employee Directory
      </div>

      <div class="card-body">

        <input
          type="text"
          class="form-control mb-3"
          placeholder="Search employee..."
          v-model="search"
        >

        <table class="table table-striped">

          <thead>
            <tr>
              <th>ID</th>
              <th>Name</th>
              <th>Department</th>
              <th>Salary</th>
<th>Net Salary</th>
<th>Status</th>
              
<th>Action</th>
            </tr>
          </thead>

          <tbody>

            <tr
              v-for="employee in filteredEmployees"
              :key="employee.id"
            >
              <td>{{ employee.id }}</td>
              <td>{{ employee.name }}</td>
              <td>{{ employee.department }}</td>
              <td>R{{ employee.salary }}</td>

<td>
  R{{ calculateNetSalary(employee.salary).toFixed(2) }}
</td>

<td>

<span
  v-if="employee.attendance === 'Present'"
  class="badge bg-success"
>
  Present
</span>

<span
  v-else-if="employee.attendance === 'Leave'"
  class="badge bg-warning text-dark"
>
  Leave
</span>

<span
  v-else
  class="badge bg-danger"
>
  Absent
</span>

</td>
              

<td>

 <button
  class="btn btn-info btn-sm me-2"
  @click="generatePayslip(employee)"
>
  Payslip
</button>

<button
  class="btn btn-warning btn-sm me-2"
  @click="requestLeave(employee)"
>
  Leave
</button>
  <button
    class="btn btn-danger btn-sm"
    @click="deleteEmployee(employee.id)"
  >
    Delete
  </button>

</td>
            </tr>

          </tbody>

        </table>

      </div>
    </div>

  </div>
<div class="card mt-4">
  <div class="card-header bg-warning">
    Leave Requests
  </div>

  <div class="card-body">

    <table class="table">

      <thead>
        <tr>
          <th>Employee</th>
          <th>Department</th>
          <th>Status</th>
        </tr>
      </thead>

      <tbody>

        <tr
          v-for="(leave,index) in leaveRequests"
          :key="index"
        >
          <td>{{ leave.employee }}</td>
          <td>{{ leave.department }}</td>
          <td>
            <span class="badge bg-warning text-dark">
              {{ leave.status }}
            </span>
          </td>
        </tr>

      </tbody>

    </table>

  </div>
</div>
<div class="card mt-4">
  <div class="card-header bg-dark text-white">
    HR Reports
  </div>

  <div class="card-body">

    <p>
      Total Employees:
      <strong>{{ employees.length }}</strong>
    </p>

    <p>
      Present:
      <strong>{{ presentCount }}</strong>
    </p>

    <p>
      On Leave:
      <strong>{{ leaveCount }}</strong>
    </p>

    <p>
      Absent:
      <strong>{{ absentCount }}</strong>
    </p>

  </div>
</div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import employeesData from './data/employees'

const employees = ref(
  JSON.parse(localStorage.getItem('employees')) ||
  employeesData
)

const search = ref('')
const leaveRequests = ref([])

const requestLeave = (employee) => {
  leaveRequests.value.push({
    employee: employee.name,
    department: employee.department,
    status: 'Pending'
  })

  alert(`${employee.name} leave request submitted`)
}
const taxRate = 0.18

const calculateNetSalary = (salary) => {
  return salary - (salary * taxRate)
}
const newEmployee = ref({
  name: '',
  department: '',
  salary: '',
  attendance: 'Present'
})
const deleteEmployee = (id) => {
  employees.value =
    employees.value.filter(
      employee => employee.id !== id
    )
}
const generatePayslip = (employee) => {

  const netSalary =
    calculateNetSalary(employee.salary)

  alert(`
Employee: ${employee.name}

Department: ${employee.department}

Gross Salary: R${employee.salary}

Tax: 18%

Net Salary: R${netSalary.toFixed(2)}
  `)

}
const addEmployee = () => {
  if (
    !newEmployee.value.name ||
    !newEmployee.value.department ||
    !newEmployee.value.salary
  ) {
    alert('Please fill all fields')
    return
  }

  employees.value.push({
    id: employees.value.length + 1,
    name: newEmployee.value.name,
    department: newEmployee.value.department,
    salary: Number(newEmployee.value.salary),
    attendance: newEmployee.value.attendance
  })

  newEmployee.value = {
    name: '',
    department: '',
    salary: '',
    attendance: 'Present'
  }
}

const filteredEmployees = computed(() => {
  return employees.value.filter(employee =>
    employee.name.toLowerCase().includes(search.value.toLowerCase()) ||
    employee.department.toLowerCase().includes(search.value.toLowerCase())
  )
})

const presentCount = computed(() =>
  employees.value.filter(e => e.attendance === 'Present').length
)

const leaveCount = computed(() =>
  employees.value.filter(e => e.attendance === 'Leave').length
)

const absentCount = computed(() =>
  employees.value.filter(e => e.attendance === 'Absent').length
)
watch(
  employees,
  (value) => {
    localStorage.setItem(
      'employees',
      JSON.stringify(value)
    )
  },
  { deep: true }
)
</script>