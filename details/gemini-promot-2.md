Replace your existing form submit handler URL with your deployed Apps Script Web App /exec URL. Sending JSON with Content-Type: text/plain;charset=utf-8 avoids CORS preflight failures while still letting your script read res.ok and data.success === true:

const APPS_SCRIPT_URL = "(https://script.google.com/macros/s/AKfycbwCcHSfoWYBLTDSReut-sVdcBF2WWp3BV3b_06m1hbYfagThX3mLi57sKNVe9qipPzx/exec)";

document.querySelectorAll("form[data-lead-form]").forEach((form) => {
  form.addEventListener("submit", async (e) => {
    e.preventDefault();

    const errorEl = form.querySelector(".form-error");
    const btn = form.querySelector('button[type="submit"]');
    const originalBtnHTML = btn.innerHTML;

    if (errorEl) {
      errorEl.textContent = "";
      errorEl.style.display = "none";
    }

    // Honeypot check
    const honey = form.querySelector('input[name="_honey"]');
    if (honey && honey.value.trim() !== "") {
      return;
    }

    // Strict 10-digit mobile number validation
    const phoneInput = form.querySelector('input[name="Phone"]');
    const phone = phoneInput ? phoneInput.value.trim() : "";
    if (!/^[0-9]{10}$/.test(phone)) {
      if (errorEl) {
        errorEl.textContent = "Please enter a valid 10-digit mobile number.";
        errorEl.style.display = "block";
      }
      if (phoneInput) phoneInput.focus();
      return;
    }

    // Build payload preserving exact input name="..." attributes
    const formData = new FormData(form);
    const payload = {};
    formData.forEach((value, key) => {
      payload[key] = typeof value === "string" ? value.trim() : value;
    });

    btn.disabled = true;
    btn.innerHTML = '<span class="btn-spinner" aria-hidden="true"></span> Sending…';

    try {
      const res = await fetch(APPS_SCRIPT_URL, {
        method: "POST",
        headers: {
          "Content-Type": "text/plain;charset=utf-8"
        },
        body: JSON.stringify(payload)
      });

      const data = await res.json();

      if (res.ok && data.success === true) {
        window.location.href = "thanks.html";
      } else {
        throw new Error(data.error || "Submission failed. Please try again.");
      }
    } catch (err) {
      btn.disabled = false;
      btn.innerHTML = originalBtnHTML;
      if (errorEl) {
        errorEl.textContent = err.message || "Something went wrong. Please try again.";
        errorEl.style.display = "block";
      }
    }
  });
});