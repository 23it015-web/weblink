<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<title>Certificate Generator</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Lato:wght@400;700&display=swap" rel="stylesheet" />
<style>
  * { box-sizing: border-box; }
  body, html {
    height: 100%;
    margin: 0;
    font-family: 'Lato', sans-serif;
    background: #0f2027;
    background: linear-gradient(135deg, #2c5364 0%, #203a43 50%, #0f2027 100%);
    overflow-x: hidden;
    color: #f0f4f8;
  }
  body::before {
    content: "";
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background-image:
      radial-gradient(circle at 20% 30%, rgba(255,255,255,0.05) 1px, transparent 1px),
      radial-gradient(circle at 70% 70%, rgba(255,255,255,0.07) 2px, transparent 2px);
    background-size: 80px 80px;
    pointer-events: none;
    z-index: 0;
  }
  .container {
    position: relative;
    max-width: 900px;
    margin: 60px auto 80px auto;
    padding: 40px 50px;
    background: rgba(255, 255, 255, 0.12);
    box-shadow:
      0 8px 32px 0 rgba(31, 38, 135, 0.37),
      0 0 0 1px rgba(255, 255, 255, 0.18);
    border-radius: 20px;
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.3);
    z-index: 1;
    color: #f0f4f8;
  }
  h1 {
    font-family: 'Playfair Display', serif;
    font-weight: 600;
    margin-bottom: 35px;
    font-size: 2.8rem;
    text-shadow: 0 1px 3px rgba(0,0,0,0.4);
    text-align: center;
  }

  /* Hide all pages by default */
  .page {
    display: none;
  }
  /* Show the active page */
  .page.active {
    display: block;
  }

  /* --- Form Styles --- */
  input {
    width: 100%;
    padding: 14px 18px;
    margin: 12px 0;
    border-radius: 12px;
    border: none;
    font-size: 1rem;
    font-weight: 400;
    background: rgba(255, 255, 255, 0.85);
    box-shadow: inset 0 1px 3px rgba(0,0,0,0.1);
    transition: box-shadow 0.3s ease;
    color: #34495e;
  }
  input:focus {
    outline: none;
    box-shadow: 0 0 10px 2px #81a1c1;
    background: #fff;
    color: #2c3e50;
  }
  button {
    padding: 14px 28px;
    margin: 20px 10px 0 0;
    font-size: 1.1rem;
    font-weight: 700;
    border-radius: 12px;
    border: none;
    background: #81a1c1;
    color: #fff;
    cursor: pointer;
    box-shadow: 0 5px 15px rgba(129, 161, 193, 0.6);
    transition: background 0.3s ease, box-shadow 0.3s ease;
    user-select: none;
  }
  button:hover {
    background: #5e81ac;
    box-shadow: 0 8px 20px rgba(94, 129, 172, 0.8);
  }
  .nav-btns {
    text-align: center;
    margin-top: 25px;
  }

  /* --- Certificate Styles --- */
  .certificate {
    background: rgba(255, 255, 255, 0.95);
    border-radius: 20px;
    border: 6px solid #81a1c1;
    padding: 60px 50px;
    position: relative;
    font-family: 'Playfair Display', serif;
    color: #2c3e50;
    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
    text-align: center;
  }
  .certificate h2 {
    font-size: 3rem;
    margin-bottom: 15px;
    letter-spacing: 2px;
    color: #4c6793;
    text-shadow: 0 1px 2px rgba(0,0,0,0.2);
  }
  .certificate p {
    font-size: 1.1rem;
    margin: 8px 0;
    font-family: 'Lato', sans-serif;
    color: #34495e;
  }
  .certificate h3 {
    font-size: 2.4rem;
    margin: 15px 0;
    color: #5e81ac;
    font-weight: 700;
  }
  .certificate h4 {
    font-size: 1.7rem;
    margin: 10px 0;
    font-weight: 500;
  }
  .signature-section {
    display: flex;
    justify-content: center;
    margin-top: 80px;
    padding: 0 40px;
    font-family: 'Lato', sans-serif;
    color: #34495e;
  }
  .signature-block {
    text-align: center;
  }
  .signature-line {
    border-top: 1.8px solid #34495e;
    margin-top: 45px;
    width: 210px;
    margin-left: auto;
    margin-right: auto;
    filter: drop-shadow(0 1px 1px rgba(0,0,0,0.1));
  }
  .watermark {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%) rotate(-25deg);
    font-size: 100px;
    color: rgba(129, 161, 193, 0.12);
    font-weight: 900;
    pointer-events: none;
    user-select: none;
    white-space: nowrap;
    letter-spacing: 20px;
  }

  /* --- Home Page Styles --- */
  #page0 .home-container {
    max-width: 500px;
    margin: 0 auto;
    text-align: center;
  }
  #page0 h1 {
    font-family: 'Playfair Display', serif;
    font-weight: 600;
    font-size: 3rem;
    margin-bottom: 30px;
    color: #f0f4f8;
    text-shadow: 0 1px 3px rgba(0,0,0,0.5);
  }
  #page0 p {
    font-size: 1.2rem;
    margin-bottom: 40px;
    color: #d0d8e6;
  }
  #page0 button.start-btn {
    padding: 18px 45px;
    font-size: 1.3rem;
    font-weight: 700;
    border-radius: 12px;
    border: none;
    background: #81a1c1;
    color: #fff;
    cursor: pointer;
    box-shadow: 0 5px 15px rgba(129, 161, 193, 0.6);
    transition: background 0.3s ease, box-shadow 0.3s ease;
    user-select: none;
  }
  #page0 button.start-btn:hover {
    background: #5e81ac;
    box-shadow: 0 8px 20px rgba(94, 129, 172, 0.8);
  }

  @media (max-width: 768px) {
    .container {
      padding: 30px 20px;
    }
    h1 {
      font-size: 2rem;
    }
    .signature-section {
      flex-direction: column;
      gap: 40px;
    }
    .signature-line {
      width: 180px;
    }
  }
</style>
</head>
<body>
  <div class="container">
    <!-- HOME PAGE -->
    <div id="page0" class="page active">
      <div class="home-container">
        <h1> Certificate Generator</h1>
        <p>Create beautiful, personalized certificates in just a few steps.</p>
        <button class="start-btn" onclick="showPage('page1')">Get Started</button>
      </div>
    </div>

    <!-- PAGE 1: Input Form -->
    <div id="page1" class="page">
      <h1>Step 1: Enter Certificate Details</h1>
      <form id="certForm">
        <input type="text" id="nameInput" name="name" placeholder="Recipient Full Name" required />
        <input type="text" id="courseInput" name="course" placeholder="Course or Achievement" required />
        <input type="date" id="dateInput" name="date" required />
        <input type="text" id="issuerInput" name="issuer" placeholder="Issuer/Organization Name" required />
        <input type="text" id="signerInput" name="signer" placeholder="Signature Name" required />
        <div class="nav-btns">
          <button type="submit">Preview Certificate</button>
        </div>
      </form>
    </div>

    <!-- PAGE 2: Certificate Preview -->
    <div id="page2" class="page">
      <h1>Your Certificate Preview</h1>
      <div class="certificate" id="certificate">
        <div class="watermark">CERTIFICATE</div>
        <h2>CERTIFICATE OF COMPLETION</h2>
        <p>This certifies that</p>
        <h3 id="recipientName">Recipient Name</h3>
        <p>has successfully completed the</p>
        <h4 id="courseName">Course or Achievement</h4>
        <p>on</p>
        <p id="dateCompleted">Date</p>
        <p>Issued by</p>
        <p id="issuerName" style="font-weight: 700; font-size: 1.2rem;"></p>
        <div class="signature-section">
          <div class="signature-block">
            <div class="signature-line"></div>
            <p id="signerName">Signature Name</p>
          </div>
        </div>
      </div>
      <div class="nav-btns">
        <button onclick="downloadCertificate()">Download Certificate</button>
        <button onclick="goBack()">Edit Details</button>
      </div>
    </div>
  </div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
  <script>
    // Show/hide pages by toggling active class
    function showPage(pageId) {
      document.querySelectorAll('.page').forEach(page => {
        page.classList.remove('active');
      });
      document.getElementById(pageId).classList.add('active');
    }

    const form = document.getElementById('certForm');

    form.addEventListener('submit', function(event) {
      event.preventDefault();

      // Get input values
      const name = document.getElementById('nameInput').value.trim();
      const course = document.getElementById('courseInput').value.trim();
      const date = document.getElementById('dateInput').value;
      const issuer = document.getElementById('issuerInput').value.trim();
      const signer = document.getElementById('signerInput').value.trim();

      // Basic validation (should already be enforced by 'required' but let's be sure)
      if (!name || !course || !date || !issuer || !signer) {
        alert('Please fill in all fields.');
        return;
      }

      // Update certificate preview
      document.getElementById('recipientName').textContent = name;
      document.getElementById('courseName').textContent = course;
      document.getElementById('dateCompleted').textContent = formatDate(date);
      document.getElementById('issuerName').textContent = issuer;
      document.getElementById('signerName').textContent = signer;

      // Show preview page
      showPage('page2');
    });

    function formatDate(d) {
      const options = { year: 'numeric', month: 'long', day: 'numeric' };
      return new Date(d).toLocaleDateString(undefined, options);
    }

    function downloadCertificate() {
      const certificate = document.getElementById('certificate');
      html2canvas(certificate, { scale: 3 }).then(canvas => {
        const name = document.getElementById('recipientName').textContent;
        const link = document.createElement('a');
        link.download = `Certificate_${name.replace(/\s+/g, '_')}.png`;
        link.href = canvas.toDataURL('image/png');
        link.click();
      });
    }

    function goBack() {
      showPage('page1');
    }
  </script>
</body>
</html>
