<script lang="ts">


  // ===== ADMIN =====
  let receiptNo = "";
  let tokenNo = "";
  let date = "";
  let time = "";

  // ===== PATIENT =====
  let patientName = "";
  let age = "";
  let gender = "";
  let mobile = "";
  let guardianName = "";

  // ===== OPD =====
  let opdType = "";
  let consultingDoctor = "";
  let complaints = "";
  let diagnosis = "";

  // ===== FINANCIAL =====
  let consultationFee = "";
  let medicineCharges = "";
  let discount = "";
  let advance = "";
  let amountWords = "";

  let preparedBy = "";
  let authorizedBy = "";

  let qrDataUrl = "";

  $: consult = Number(consultationFee) || 0;
  $: meds = Number(medicineCharges) || 0;
  $: disc = Number(discount) || 0;
  $: adv = Number(advance) || 0;
  $: total = consult + meds;
  $: netAmount = total - disc - adv;




  function printBill() {
  
    setTimeout(() => window.print(), 300);
  }
</script>

<!-- ================= FRONTEND FORM ================= -->
<div class="no-print form-section">
  <div class="form-card">
   
  <h2 class="title flex items-center justify-center mt-4 mb-4">OPD RECEIPT</h2>
   

    <div class="grid">
      <input placeholder="Receipt No" bind:value={receiptNo} />
      <input placeholder="Token No" bind:value={tokenNo} />
    </div>

    <div class="grid">
      <input type="date" bind:value={date} />
      <input placeholder="Time" bind:value={time} />
    </div>

    <input placeholder="Patient Name" bind:value={patientName} />

    <div class="grid">
      <input placeholder="Age" bind:value={age} />
      <input placeholder="Gender" bind:value={gender} />
    </div>

    <input placeholder="Guardian Name (Optional)" bind:value={guardianName} />
    <input placeholder="Patient Mobile" bind:value={mobile} />

    <input placeholder="OPD Type (General / Emergency)" bind:value={opdType} />
    <input placeholder="Consulting Doctor" bind:value={consultingDoctor} />

    <input placeholder="Patient Complaints (Optional)" bind:value={complaints} />
    <input placeholder="Diagnosis (Optional)" bind:value={diagnosis} />

    <div class="grid">
      <input placeholder="Consultation Fee" bind:value={consultationFee} />
      <input placeholder="Medicine Charges" bind:value={medicineCharges} />
    </div>

    <div class="grid">
      <input placeholder="Discount" bind:value={discount} />
      <input placeholder="Advance Paid" bind:value={advance} />
    </div>

    <input placeholder="Prepared By" bind:value={preparedBy} />
    <input placeholder="Authorized Signatory" bind:value={authorizedBy} />
    <input placeholder="Amount in Words (Optional)" bind:value={amountWords} />

    <button on:click={printBill}>
      Generate & Print OPD Receipt
    </button>
  </div>
</div>

<!-- ================= PRINTABLE BILL ================= -->
<div class="bill">
 <div class="header">
  <img src="/rohit-logo.png"  class="logo h-38" alt="logo" />

  <div class="clinic-info">
    <h1>रोहित क्लिनिक सेंटर</h1>
    
    <p>पता: न्यू सरकारी हॉस्पिटल आनंद टोकीज़ मार्केटिंग सोसायटी, भांडेर</p>
    <p>Mobile: 7071989418, 8739008649</p>
  </div>

  {#if qrDataUrl}
    <img src={qrDataUrl} class="qr" alt="QR" />
  {/if}
</div>
  <h2 class="title flex items-center justify-center mt-4">OPD RECEIPT</h2>

  <div class="info">
    <div>
      {#if patientName}<p><b>Patient:</b> {patientName}</p>{/if}
      {#if age || gender}<p><b>Age/Gender:</b> {age} / {gender}</p>{/if}
      {#if guardianName}<p><b>Guardian:</b> {guardianName}</p>{/if}
      {#if mobile}<p><b>Mobile:</b> {mobile}</p>{/if}
      {#if consultingDoctor}<p><b>Doctor:</b> {consultingDoctor}</p>{/if}
      {#if opdType}<p><b>OPD Type:</b> {opdType}</p>{/if}
    </div>

    <div>
      {#if receiptNo}<p><b>Receipt No:</b> {receiptNo}</p>{/if}
      {#if tokenNo}<p><b>Token No:</b> {tokenNo}</p>{/if}
      {#if date}<p><b>Date:</b> {date}</p>{/if}
      {#if time}<p><b>Time:</b> {time}</p>{/if}
    </div>
  </div>

  {#if complaints || diagnosis}
    <hr />
    {#if complaints}<p><b>Complaints:</b> {complaints}</p>{/if}
    {#if diagnosis}<p><b>Diagnosis:</b> {diagnosis}</p>{/if}
  {/if}

  <hr />

  <table>
    <thead>
      <tr>
        <th>Description</th>
        <th>Amount</th>
      </tr>
    </thead>
    <tbody>
      {#if consult > 0}
        <tr><td>Consultation Fee</td><td>{consult}</td></tr>
      {/if}
      {#if meds > 0}
        <tr><td>Medicine Charges</td><td>{meds}</td></tr>
      {/if}
      <tr><td><b>Total</b></td><td><b>{total}</b></td></tr>

      {#if disc > 0}
        <tr><td>Discount</td><td>- {disc}</td></tr>
      {/if}
      {#if adv > 0}
        <tr><td>Advance</td><td>- {adv}</td></tr>
      {/if}

      <tr><td><b>Net Payable</b></td><td><b>{netAmount}</b></td></tr>
    </tbody>
  </table>

  {#if amountWords}
    <p><b>Amount in Words:</b> {amountWords}</p>
  {/if}

  <div class="footer">
    {#if preparedBy}<p>Prepared By: {preparedBy}</p>{/if}
    {#if authorizedBy}<p>Authorized Signatory: {authorizedBy}</p>{/if}
  </div>
</div>

<style>
/* SAME STYLES AS ULTRASOUND – DO NOT CHANGE */
.form-section {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg,#e0f2fe,#eef2ff);
}

.form-card {
  width: 480px;
  padding: 30px;
  border-radius: 18px;
  background: rgba(255,255,255,0.85);
  backdrop-filter: blur(10px);
  box-shadow: 0 20px 40px rgba(0,0,0,0.15);
}

.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

input {
  width: 100%;
  padding: 10px;
  margin-bottom: 10px;
  border-radius: 8px;
  border: 1px solid #ccc;
}

button {
  width: 100%;
  padding: 14px;
  background: linear-gradient(to right,#2563eb,#1e40af);
  color: white;
  font-weight: bold;
  border-radius: 10px;
  border: none;
  cursor: pointer;
}

/* ===== BILL ===== */
.bill {
  width: 210mm;
  min-height: 148mm;
  padding: 10mm;
  font-family: Arial;
  font-size: 13px;
}

.header {
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  border-bottom: 2px solid black;
  padding-bottom: 8px;
}

.clinic-info {
  text-align: center;
}

.clinic-info h1 {
  margin: 0;
  font-size: 22px;
  font-weight: 900;
  letter-spacing: 0.5px;
}

.clinic-info h3 {
  margin: 2px 0;
  font-size: 15px;
  font-weight: 800;
}

.clinic-info p {
  margin: 0;
  font-size: 12px;
  font-weight: 600;
}

.logo {
  height: 120px;
}

.qr {
  height: 85px;
}


table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}

th, td {
  border: 1px solid black;
  padding: 6px;
}

.footer {
  margin-top: 20px;
  display: flex;
  justify-content: space-between;
}

@media print {
  .no-print { display: none !important; }
  body { margin: 0; }
}

@page {
  size: A4;
  margin: 0;
}
</style>
