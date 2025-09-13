<!-- display.php -->
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <title>แสดงข้อมูล</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="container mt-5">
  <h2>ข้อมูลนักเรียน</h2>
  <table class="table table-bordered">
    <thead class="table-light">
      <tr>
        <th>เลขที่</th>
        <th>ชื่อ-นามสกุล</th>
        <th>ห้องเรียน</th>
        <th>แผนการเรียน</th>
        <th>เพศ</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><?php echo htmlspecialchars($_GET["no"]); ?></td>
        <td><?php echo htmlspecialchars($_GET["name"]); ?></td>
        <td><?php echo htmlspecialchars($_GET["class"]); ?></td>
        <td><?php echo htmlspecialchars($_GET["plan"]); ?></td>
        <td><?php echo htmlspecialchars($_GET["gender"]); ?></td>
      </tr>
    </tbody>
  </table>
</body>
</html>
