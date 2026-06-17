import { useState } from 'react'
import './App.css'

function App() {
  const [student, setStudent] = useState({
    name: '', email: '', regno: '',
    phno: '', gender: '', dept: '', skills: []
  })

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target
    if (type === 'checkbox') {
      setStudent(prev => ({
        ...prev,
        skills: checked
          ? [...prev.skills, value]
          : prev.skills.filter(s => s !== value)
      }))
    } else {
      setStudent(prev => ({ ...prev, [name]: value }))
    }
  }

  const handleSubmit = (e) => {
    e.preventDefault()
    alert(`Student Registered!\nName: ${student.name}\nEmail: ${student.email}\nRegNo: ${student.regno}\nPhone: ${student.phno}\nGender: ${student.gender}\nDept: ${student.dept}\nSkills: ${student.skills.join(', ')}`)
  }

  return (
    <div className="app">
      <div className="card">
        <div className="card-header">
          <h1>Student Registration Form</h1>
          <p>Fill in all fields and click Submit to register</p>
        </div>

        <form onSubmit={handleSubmit} className="form">

          <div className="field">
            <label>Full Name</label>
            <input type="text" name="name" value={student.name} onChange={handleChange} placeholder="e.g. Sandeep Kumar" required />
          </div>

          <div className="field">
            <label>Email Address</label>
            <input type="email" name="email" value={student.email} onChange={handleChange} placeholder="e.g. sandeep@college.edu" required />
          </div>

          <div className="field">
            <label>Registration No.</label>
            <input type="text" name="regno" value={student.regno} onChange={handleChange} placeholder="e.g. 22CS1001" required />
          </div>

          <div className="field">
            <label>Phone Number</label>
            <input type="number" name="phno" value={student.phno} onChange={handleChange} placeholder="e.g. 9876543210" required />
          </div>

          <div className="divider" />

          <div className="field field-top">
            <label>Gender</label>
            <div className="inline-group">
              {['Male', 'Female', 'Other'].map(g => (
                <label key={g} className="radio-opt">
                  <input type="radio" name="gender" value={g}
                    checked={student.gender === g} onChange={handleChange} required />
                  {g}
                </label>
              ))}
            </div>
          </div>

          <div className="field">
            <label>Department</label>
            <select name="dept" value={student.dept} onChange={handleChange} required>
              <option value="">— Select —</option>
              {['CSE','CSD','CIC','CSM','IT','AIML','MECH','CE'].map(d => (
                <option key={d} value={d}>{d}</option>
              ))}
            </select>
          </div>

          <div className="divider" />

          <div className="field field-top">
            <label>Skills</label>
            <div className="inline-group">
              {['Python', 'SQL', 'Excel', 'PowerBI', 'EDA'].map(skill => (
                <label key={skill} className="check-opt">
                  <input type="checkbox" name="skills" value={skill}
                    checked={student.skills.includes(skill)} onChange={handleChange} />
                  {skill}
                </label>
              ))}
            </div>
          </div>

          <div className="btn-row">
            <button type="reset" className="btn-reset">Reset</button>
            <button type="submit" className="btn-submit">Submit →</button>
          </div>

        </form>
      </div>
    </div>
  )
}

export default App  
