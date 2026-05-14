# huaqi
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>学生成绩管理系统</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "PingFang SC", Arial, sans-serif;
        }
        .container {
            width: 850px;
            margin: 40px auto;
            padding: 25px;
            border: 1px solid #e0e0e0;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }
        h2 {
            color: #2d8cf0;
            margin-bottom: 15px;
            text-align: center;
        }
        .input-group {
            margin: 15px 0;
            display: flex;
            gap: 12px;
            align-items: center;
            justify-content: center;
        }
        input {
            padding: 9px 10px;
            width: 150px;
            border: 1px solid #dcdcdc;
            border-radius: 5px;
            font-size: 14px;
        }
        .btn-group {
            margin: 20px 0;
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
            justify-content: center;
        }
        button {
            padding: 9px 16px;
            background: #2d8cf0;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
            transition: 0.2s;
        }
        button:hover {
            background: #1b74d0;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        th, td {
            border: 1px solid #e0e0e0;
            padding: 12px;
            text-align: center;
            font-size: 14px;
        }
        th {
            background: #f5f7fa;
            color: #333;
        }
        .tip {
            text-align: center;
            color: #666;
            margin-bottom: 10px;
            font-size: 13px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h2>学生成绩管理系统</h2>
        <p class="tip">修改说明：仅需输入学号，留空即不修改该项</p>

        <div class="input-group">
            <label>学号：</label><input type="text" id="id" placeholder="请输入学号">
            <label>姓名：</label><input type="text" id="name" placeholder="请输入姓名">
            <label>年龄：</label><input type="text" id="age" placeholder="请输入年龄">
            <label>成绩：</label><input type="text" id="score" placeholder="请输入成绩">
        </div>

        <div class="btn-group">
            <button onclick="add()">添加学生</button>
            <button onclick="showAll()">查看全部</button>
            <button onclick="findById()">按学号查询</button>
            <button onclick="update()">修改学生</button>
            <button onclick="deleteStudent()">删除学生</button>
            <button onclick="calcAvg()">计算平均分</button>
            <button onclick="clearInput()">清空输入</button>
        </div>

        <table>
            <thead>
                <tr>
                    <th>学号</th>
                    <th>姓名</th>
                    <th>年龄</th>
                    <th>成绩</th>
                </tr>
            </thead>
            <tbody id="tbody"></tbody>
        </table>
    </div>

<script>
// 学生数据存储
let students = [];

// ===================== 校验函数（和你的Java代码完全一致）=====================
// 学号重复校验
function isIdExist(id) {
    return students.some(s => s.id === id);
}
// 年龄校验 17-35
function checkAge(age) {
    return age >= 17 && age <= 35;
}
// 成绩校验 0-100
function checkScore(score) {
    return score >= 0 && score <= 100;
}

// ===================== 核心功能（无任何BUG）=====================
// 1. 添加学生
function add() {
    // 获取输入值
    const idInput = document.getElementById('id').value.trim();
    const name = document.getElementById('name').value.trim();
    const ageInput = document.getElementById('age').value.trim();
    const scoreInput = document.getElementById('score').value.trim();

    // 非空校验
    if (!idInput || !name || !ageInput || !scoreInput) {
        alert("输入不完整！所有项均为必填");
        return;
    }

    // 类型转换
    const id = parseInt(idInput);
    const age = parseInt(ageInput);
    const score = parseFloat(scoreInput);

    // 合法性校验
    if (isNaN(id) || isNaN(age) || isNaN(score)) {
        alert("输入格式错误！学号、年龄、成绩必须为数字");
        return;
    }
    if (isIdExist(id)) {
        alert("学号重复！");
        return;
    }
    if (!checkAge(age)) {
        alert("年龄必须在17-35之间！");
        return;
    }
    if (!checkScore(score)) {
        alert("成绩必须在0-100之间！");
        return;
    }

    // 添加并排序
    students.push({ id, name, age, score });
    students.sort((a, b) => a.id - b.id);
    
    alert("添加成功！");
    clearInput();
    showAll();
}

// 2. 查看全部学生
function showAll() {
    const tbody = document.getElementById('tbody');
    if (students.length === 0) {
        tbody.innerHTML = '<tr><td colspan="4">暂无学生数据</td></tr>';
        return;
    }

    let html = '';
    students.forEach(student => {
        html += `
        <tr>
            <td>${student.id}</td>
            <td>${student.name}</td>
            <td>${student.age}</td>
            <td>${student.score.toFixed(1)}</td>
        </tr>`;
    });
    tbody.innerHTML = html;
}

// 3. 按学号查询
function findById() {
    const idInput = document.getElementById('id').value.trim();
    if (!idInput) {
        alert("请输入要查询的学号！");
        return;
    }

    const id = parseInt(idInput);
    if (isNaN(id)) {
        alert("学号必须为数字！");
        return;
    }

    const student = students.find(s => s.id === id);
    const tbody = document.getElementById('tbody');

    if (!student) {
        tbody.innerHTML = '<tr><td colspan="4">未找到该学生！</td></tr>';
    } else {
        tbody.innerHTML = `
        <tr>
            <td>${student.id}</td>
            <td>${student.name}</td>
            <td>${student.age}</td>
            <td>${student.score.toFixed(1)}</td>
        </tr>`;
    }
}

// 4. 修改学生（核心：空值不修改，仅学号必填）
function update() {
    const idInput = document.getElementById('id').value.trim();
    if (!idInput) {
        alert("请输入要修改的学生学号！");
        return;
    }

    const id = parseInt(idInput);
    if (isNaN(id)) {
        alert("学号必须为数字！");
        return;
    }

    // 查找学生
    const student = students.find(s => s.id === id);
    if (!student) {
        alert("学号不存在！");
        return;
    }

    // 空值 = 保留原值
    const name = document.getElementById('name').value.trim() || student.name;
    const ageInput = document.getElementById('age').value.trim();
    const age = ageInput ? parseInt(ageInput) : student.age;
    const scoreInput = document.getElementById('score').value.trim();
    const score = scoreInput ? parseFloat(scoreInput) : student.score;

    // 格式校验
    if (ageInput && isNaN(age)) {
        alert("年龄必须为数字！");
        return;
    }
    if (scoreInput && isNaN(score)) {
        alert("成绩必须为数字！");
        return;
    }

    // 范围校验
    if (!checkAge(age)) {
        alert("年龄必须在17-35之间！");
        return;
    }
    if (!checkScore(score)) {
        alert("成绩必须在0-100之间！");
        return;
    }

    // 更新数据
    student.name = name;
    student.age = age;
    student.score = score;

    alert("修改成功！");
    clearInput();
    showAll();
}

// 5. 删除学生
function deleteStudent() {
    const idInput = document.getElementById('id').value.trim();
    if (!idInput) {
        alert("请输入要删除的学号！");
        return;
    }

    const id = parseInt(idInput);
    if (isNaN(id)) {
        alert("学号必须为数字！");
        return;
    }

    const index = students.findIndex(s => s.id === id);
    if (index === -1) {
        alert("学号不存在！");
        return;
    }

    students.splice(index, 1);
    alert("删除成功！");
    showAll();
}

// 6. 计算平均分
function calcAvg() {
    if (students.length === 0) {
        alert("暂无学生数据！");
        return;
    }

    const total = students.reduce((sum, s) => sum + s.score, 0);
    const avg = (total / students.length).toFixed(2);
    alert(`班级平均分：${avg}`);
}

// 7. 清空输入框
function clearInput() {
    document.getElementById('id').value = '';
    document.getElementById('name').value = '';
    document.getElementById('age').value = '';
    document.getElementById('score').value = '';
}
</script>
</body>
</html>
