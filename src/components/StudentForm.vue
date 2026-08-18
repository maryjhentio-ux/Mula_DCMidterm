<script setup>
import { ref } from 'vue'

const field = { ref }
const StudentName = { ref }
const StudentID = { ref }
const Email = { ref }
const Course = { ref }
const YearLevel = { ref }
const Agreement = { ref }
const StudentInformation = { ref }

</script>

<template>
<h1>StudentForm</h1>
<form @submit="Field">
    <label>Student Name</label>
    <input
    placeholder="Enter your StudentName"
    required
    />
    <br/>
    <br/>
    <label>Student ID</label>
    <input
    placeholder="Enter your StudentID"
    required
    />
    <br/>
    <br/>
    <label>Email</label>
    <input
    v-model ="Email"
    placeholder="Enter your Email"
    required
    />
    <br/>
    <br/>
    <label>Course</label>
    <select Course ="BS Information Technology">BS Information Technology</select>
    <select Course ="BS Computer Science">BS Computer Science</select>
    <select Course ="BS Information System">BS Information System</select>
    />
    <br/>
    <br/>
    <label>YearLevel</label>
    <select> Year=""</select>
    
</form>
</template>
