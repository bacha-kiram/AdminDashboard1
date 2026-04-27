# AdminDashboard1
AdminDashboard
import React, { useState, useEffect } from 'react';

function AdminDashboard({ user }) {
  // Employees state
  const [employees, setEmployees] = useState([]);
  const [showEmployeeForm, setShowEmployeeForm] = useState(false);
  const [newEmployee, setNewEmployee] = useState({
    username: '',
    password: '',
    name: '',
    surname: '',
    phone: '',
    tasks: '',
    workHours: ''
  });

  // Complaints state
  const [complaints, setComplaints] = useState([]);
  
  // Load data from localStorage on mount
  useEffect(() => {
    // Load employees
    const storedEmployees = localStorage.getItem('fuelStationEmployees');
    if (storedEmployees) {
      setEmployees(JSON.parse(storedEmployees));
    } else {
      // Default demo employees
      const defaultEmployees = [
        {
          id: 1,
          username: 'employee',
          password: 'emp123',
          name: 'سارة',
          surname: 'أحمد',
          phone: '0555123456',
          tasks: 'تعبئة الوقود، تنظيف الزجاج',
          workHours: '8:00 صباحاً - 4:00 عصراً'
        }
      ];
      setEmployees(defaultEmployees);
      localStorage.setItem('fuelStationEmployees', JSON.stringify(defaultEmployees));
    }

    // Load complaints
    const storedComplaints = localStorage.getItem('fuelStationComplaints');
    if (storedComplaints) {
      setComplaints(JSON.parse(storedComplaints));
    } else {
      // Demo complaints
      const defaultComplaints = [
        {
          id: 1,
          name: 'كريم',
          surname: 'بن علي',
          phone: '0777123456',
          subject: 'تأخر في الخدمة',
          date: '2025-04-19',
          status: 'pending'
        }
      ];
      setComplaints(defaultComplaints);
      localStorage.setItem('fuelStationComplaints', JSON.stringify(defaultComplaints));
    }
  }, []);

  // Save employees to localStorage whenever they change
  useEffect(() => {
    localStorage.setItem('fuelStationEmployees', JSON.stringify(employees));
  }, [employees]);

  // Save complaints to localStorage
  useEffect(() => {
    localStorage.setItem('fuelStationComplaints', JSON.stringify(complaints));
  }, [complaints]);

  // Handle employee input changes
  const handleEmployeeInput = (e) => {
    setNewEmployee({ ...newEmployee, [e.target.name]: e.target.value });
  };

  // Add new employee
  const addEmployee = (e) => {
    e.preventDefault();
    if (!newEmployee.username || !newEmployee.password) {
      alert('يرجى إدخال اسم المستخدم وكلمة المرور');
      return;
    }
    const newId = employees.length > 0 ? Math.max(...employees.map(emp => emp.id)) + 1 : 1;
    const employee = {
      id: newId,
      ...newEmployee
    };
    setEmployees([...employees, employee]);
    setNewEmployee({
      username: '',
      password: '',
      name: '',
      surname: '',
      phone: '',
      tasks: '',
      workHours: ''
    });
    setShowEmployeeForm(false);
    alert('تم إضافة الموظف بنجاح');
  };

  // Delete employee
  const deleteEmployee = (id) => {
    if (window.confirm('هل أنت متأكد من حذف هذا الموظف؟')) {
      setEmployees(employees.filter(emp => emp.id !== id));
    }
  };

  // Delete complaint
  const deleteComplaint = (id) => {
    if (window.confirm('هل تم حل هذه الشكوى؟ تأكيد الحذف')) {
      setComplaints(complaints.filter(c => c.id !== id));
    }
  };

  return (
    <div className="dashboard admin-dashboard">
      <h2>لوحة تحكم المدير</h2>
      <p>مرحباً {user.name} (مدير النظام)</p>

      {/* Employees Section */}
      <div className="admin-section">
        <div className="section-header">
          <h3>👥 إدارة الموظفين</h3>
          <button className="btn-add" onClick={() => setShowEmployeeForm(!showEmployeeForm)}>
            {showEmployeeForm ? 'إلغاء' : '+ إضافة موظف جديد'}
          </button>
        </div>

        {showEmployeeForm && (
          <form className="employee-form" onSubmit={addEmployee}>
            <div className="form-row">
              <input type="text" name="username" placeholder="اسم المستخدم" value={newEmployee.username} onChange={handleEmployeeInput} required />
              <input type="password" name="password" placeholder="كلمة المرور" value={newEmployee.password} onChange={handleEmployeeInput} required />
            </div>
            <div className="form-row">
              <input type="text" name="name" placeholder="الاسم" value={newEmployee.name} onChange={handleEmployeeInput} />
              <input type="text" name="surname" placeholder="اللقب" value={newEmployee.surname} onChange={handleEmployeeInput} />
            </div>
            <div className="form-row">
              <input type="tel" name="phone" placeholder="رقم الهاتف" value={newEmployee.phone} onChange={handleEmployeeInput} />
            </div>
            <div className="form-row">
              {/* <input type="text" name="tasks" placeholder="المهام (مثال: تعبئة، صيانة)" value={newEmployee.tasks} onChange={handleEmployeeInput} /> */}
              <select   name="tasks"   value={newEmployee.tasks}  onChange={handleEmployeeInput}  style={{ padding: '8px', borderRadius: '4px' }}>
                 <option value="">اختر  الوظيفة</option>
                 <option value="تعبئة">تعبئة</option>
                 <option value="صيانة">صيانة</option>
                 <option value="تنظيم">تنظيم</option>
              </select>
              <select   name="workHours"   value={newEmployee.workHours}  onChange={handleEmployeeInput}  style={{ padding: '8px', borderRadius: '4px' }}>
                 <option value="">اختر وقت العمل</option>
                 <option value="8am-2pm">8ص - 4م</option>
                 <option value="2pm-8pm">9ص - 5م</option>
                 <option value="8pm-8am">10ص - 6م</option>
              </select>
            </div>
            <button type="submit" className="btn-submit">إنشاء حساب</button>
          </form>
        )}

        <div className="employee-list">
          <table className="data-table">
            <thead>
              <tr>
                <th>اسم المستخدم</th>
                <th>الاسم واللقب</th>
                <th>رقم الهاتف</th>
                <th>المهام</th>
                <th>وقت العمل</th>
                <th>إجراء</th>
              </tr>
            </thead>
            <tbody>
              {employees.map(emp => (
                <tr key={emp.id}>
                  <td>{emp.username}</td>
                  <td>{emp.name} {emp.surname}</td>
                  <td>{emp.phone}</td>
                  <td>{emp.tasks}</td>
                  <td>{emp.workHours}</td>
                  <td>
                    <button className="btn-delete" onClick={() => deleteEmployee(emp.id)}>حذف</button>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </div>

      {/* Complaints Section */}
      <div className="admin-section">
        <div className="section-header">
          <h3>📢 الشكاوى</h3>
        </div>
        <div className="complaints-list">
          {complaints.length === 0 ? (
            <p>لا توجد شكاوى حالياً</p>
          ) : (
            <table className="data-table">
              <thead>
                <tr>
                  <th>الاسم واللقب</th>
                  <th>رقم الهاتف</th>
                  <th>الموضوع</th>
                  <th>التاريخ</th>
                  <th>إجراء</th>
                </tr>
              </thead>
              <tbody>
                {complaints.map(c => (
                  <tr key={c.id}>
                    <td>{c.name} {c.surname}</td>
                    <td>{c.phone}</td>
                    <td>{c.subject}</td>
                    <td>{c.date}</td>
                    <td>
                      <button className="btn-delete" onClick={() => deleteComplaint(c.id)}>حذف بعد الحل</button>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          )}
        </div>
      </div>
    </div>
  );
}

export default AdminDashboard;
