# Q2-SkillsTest
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>index.html</title>

    <!-- CSS -->
    <link rel="stylesheet" href="style.css">

    <!-- Latest compiled and minified CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Latest compiled JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>

</head>
<body>

<nav class="navbar navbar-expand-sm bg-white shadow">
  <div class="container-fluid">
    <a class="navbar-brand" href="ob.jpg">
      <img src="ob.jpg" style="width:40px;" class="rounded-pill"> 
    </a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#mynavbar">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="mynavbar">
      <ul class="navbar-nav me-auto">
        <li class="nav-item">
          <a class="nav-link" href="enroll.html">Enroll Now!</a>
        </li>
      </ul>
      <form class="d-flex">
        <input class="form-control me-2" type="text" placeholder="Search">
        <button class="btn btn-primary" type="button">Search</button>
      </form>
    </div>
  </div>
</nav>

<div class="hero m-2">
<h1 class="m-4">
    <a class="navbar-brand" href="ob.jpg">
      <img src="ob.jpg" style="width: 30px" class="rounded-pill"> 
    </a>
    OBMC STUDENT ENROLLMENT FORM
</h1>

<div class="container-fluid rounded p-4" id="form">
    <form action="">
        <h2 class="text-center">Student Information</h2>
            <br>
        <div class="row">
    <div class="col-md-6 mb-3">
        <label class="form-label muted">First Name</label>
        <input type="text" class="form-control" placeholder="First Name">
    </div>
    <div class="col-md-6 mb-3">
        <label class="form-label muted">Last Name</label>
        <input type="text" class="form-control" placeholder="Last Name">
    </div>
    <div class="col-mb-6 mb-3">
    <label class="form-label">Birthdate</label>
    <input type="date" class="form-control" name="birthdate"><br>
    <div class="col-mb-6 mb-3">
    <label class="form-label">Gender</label>
    <select class="form-select" name="gender" required>
        <option value="" selected disabled>Select Gender</option>
        <option value="Male">Male</option>
        <option value="Female">Female</option>
        <option value="Prefer not to say">Prefer not to say</option>
    </select>
    </div>
    <div class="mb-3">
    <label class="form-label">Grade Level</label>
    <select class="form-select" name="grade_level" required>
        <option value="" selected disabled>Select Grade Level</option>
        <option value="Casa">Casa (Pre-Kindergarten)</option>
        <option value="Advanced Casa">Advanced Casa (Kindergarten)</option>
        <option value="Primary">Primary (Grade 1-3)</option>
        <option value="Intermediate">Intermediate (Grade 4-6)</option>
        <option value="Junior High School">Junior High School (Grade 7-10)</option>
        <option value="Senior High School">Senior High School (Grade 11-12)</option>
    </select>
    </div>
    <h2 class="text-center mt-3">Contact Details</h2><br>
    <div class="col-md-6 mb-3">
        <label class="form-label">Email Address</label>
        <input type="text" class="form-control" placeholder="student@example.com">
    </div>
    <div class="col-md-6 mb-3">
        <label class="form-label">Contact Number</label>
        <input type="text" class="form-control" placeholder="0912-345-6789">
    </div>
<div id="other">
    <h2 class="text-center mt-3 ">Other Information</h2><br>
    <p>Mode of Learning</p>
    <div class="d-flex gap-5">
    <div>
        <input type="radio" name="learning" value="Online"> Online
    </div>

    <div>
        <input type="radio" name="learning" value="Face to Face"> Face to Face
    </div>
    <div class="form-check">
    <input class="form-check-input" type="checkbox" id="agreement" required>
    <label class="form-check-label" for="agreement">
        I agree to the terms and conditions.
    </label>
    <div>
</div><br>
<div class="d-flex justify-content-center gap-2 mt-3"><br>
    <button type="submit" class="btn btn-primary w-100">
        Submit Enrollment
    </button>
</div>
</form>
<footer class="text-center mt-4 py-3 text-white">
    &copy; 2026 Student Enrollment Page | Renzo G. Madrono | 9-Sapphire
</footer>
</body>
</html>
