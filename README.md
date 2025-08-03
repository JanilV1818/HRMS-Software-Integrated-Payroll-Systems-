# HRMS-Software-Integrated-Payroll-Systems-
Automate employee management and payroll calculation with a modern web interface.

Login Page (React + HTML5/CSS3)
// src/pages/Login.js
import React, { useState } from 'react';
import './Login.css';

function Login() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  const handleLogin = async () => {
    const res = await fetch('/api/login', {
      method: 'POST',
      headers: {'Content-Type': 'application/json'},
      body: JSON.stringify({ email, password })
    });
    const data = await res.json();
    alert(data.message);
  };

  return (
    <div className="login-container">
      <h2>Login to HRMS</h2>
      <input type="email" placeholder="Email" onChange={e => setEmail(e.target.value)} />
      <input type="password" placeholder="Password" onChange={e => setPassword(e.target.value)} />
      <button onClick={handleLogin}>Login</button>
    </div>
  );
}

Login.css

.login-container {
  width: 300px;
  margin: auto;
  padding: 30px;
  background: #f0f0f0;
  border-radius: 10px;
}
input {
  width: 100%;
  padding: 10px;
  margin-bottom: 15px;
}
button {
  width: 100%;
  padding: 10px;
  background: #007bff;
  color: white;
  border: none;
}

MySQL
CREATE TABLE employees (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255),
  email VARCHAR(255),
  designation VARCHAR(255),
  salary DECIMAL(10, 2)
);

CREATE TABLE attendance (
  id INT AUTO_INCREMENT PRIMARY KEY,
  employee_id INT,
  date DATE,
  status ENUM('Present', 'Absent', 'Leave')
);

CREATE TABLE payroll (
  id INT AUTO_INCREMENT PRIMARY KEY,
  employee_id INT,
  month VARCHAR(10),
  basic DECIMAL(10, 2),
  hra DECIMAL(10, 2),
  deductions DECIMAL(10, 2),
  net_salary DECIMAL(10, 2)
);

const express = require('express');
const mysql = require('mysql2');
const cors = require('cors');

const app = express();
app.use(cors());
app.use(express.json());

const db = mysql.createConnection({
  host: 'localhost',
  user: 'root',
  password: '',
  database: 'hrms'
});

app.post('/api/login', (req, res) => {
  const { email, password } = req.body;
  // Add authentication logic
  res.json({ message: 'Logged in successfully' });
});

app.get('/api/employees', (req, res) => {
  db.query('SELECT * FROM employees', (err, results) => {
    if (err) return res.status(500).send(err);
    res.json(results);
  });
});

app.listen(5000, () => console.log('Server running on port 5000'));

Payroll Calculation Logic (Example)

app.post('/api/calculate-payroll', (req, res) => {
  const { employee_id, month } = req.body;

  db.query('SELECT salary FROM employees WHERE id = ?', [employee_id], (err, results) => {
    if (err || results.length === 0) return res.sendStatus(500);

    const basic = results[0].salary;
    const hra = basic * 0.2;
    const deductions = basic * 0.1;
    const net_salary = basic + hra - deductions;

    db.query('INSERT INTO payroll (employee_id, month, basic, hra, deductions, net_salary) VALUES (?, ?, ?, ?, ?, ?)',
      [employee_id, month, basic, hra, deductions, net_salary], (err2) => {
        if (err2) return res.sendStatus(500);
        res.json({ message: 'Payroll calculated and stored successfully' });
      });
  });
});

Dashboard UI (React Snippet)

function Dashboard() {
  const [employees, setEmployees] = useState([]);

  useEffect(() => {
    fetch('/api/employees')
      .then(res => res.json())
      .then(data => setEmployees(data));
  }, []);

  return (
    <div>
      <h1>HRMS Dashboard</h1>
      <table>
        <thead><tr><th>Name</th><th>Email</th><th>Salary</th></tr></thead>
        <tbody>
          {employees.map(emp => (
            <tr key={emp.id}>
              <td>{emp.name}</td><td>{emp.email}</td><td>{emp.salary}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}



export default Login;

