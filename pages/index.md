---
layout: page-full-width
title: Home
permalink: /
---
---
title: Event Info
layout: page
---

<div id="event-starter" data-countdown="2027-06-11T10:00:00-04:00" class="container my-4">
  <div class="row align-items-center g-4">
    <!-- Left-aligned main event details -->
    <div class="col-md-7 text-start">
      <h1 class="fw-bold mb-3">Event Details</h1>
      <p class="mb-2"><strong>Date:</strong> June 11th and 12th, 2027, 10 a.m.–9 p.m.</p>
      <p class="mb-3"><strong>Location:</strong> Bloomington Convention Center, located at 310 S College Ave, Bloomington, IN 47403</p>
      <a href="https://www.bloomingtonconvention.com/" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
        Visit Bloomington Convention Center
      </a>
    </div>

    <!-- Right-side countdown clock -->
    <div class="col-md-5">
      <div class="border rounded p-3 bg-light text-center">
        <div class="fw-bold text-uppercase small mb-2">Countdown to Event</div>
        <div class="row g-2" aria-live="polite">
          <div class="col-3">
            <div class="border rounded bg-white p-2">
              <div class="fs-4 fw-bold" data-unit="days">000</div>
              <div class="small text-muted">Days</div>
            </div>
          </div>
          <div class="col-3">
            <div class="border rounded bg-white p-2">
              <div class="fs-4 fw-bold" data-unit="hours">00</div>
              <div class="small text-muted">Hours</div>
            </div>
          </div>
          <div class="col-3">
            <div class="border rounded bg-white p-2">
              <div class="fs-4 fw-bold" data-unit="minutes">00</div>
              <div class="small text-muted">Mins</div>
            </div>
          </div>
          <div class="col-3">
            <div class="border rounded bg-white p-2">
              <div class="fs-4 fw-bold" data-unit="seconds">00</div>
              <div class="small text-muted">Secs</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Small banner below -->
  <div class="alert alert-secondary text-center mt-4 mb-0" role="region" aria-label="Sponsors">
    <strong>Thank you to our sponsors!</strong>
  </div>
</div>

<script>
(function () {
  var wrapper = document.getElementById("event-starter");
  if (!wrapper) return;

  var target = new Date(wrapper.getAttribute("data-countdown")).getTime();
  if (isNaN(target)) return;

  var daysEl = wrapper.querySelector('[data-unit="days"]');
  var hoursEl = wrapper.querySelector('[data-unit="hours"]');
  var minsEl = wrapper.querySelector('[data-unit="minutes"]');
  var secsEl = wrapper.querySelector('[data-unit="seconds"]');

  function tick() {
    var diff = Math.max(0, target - Date.now());
    var days = Math.floor(diff / (1000 * 60 * 60 * 24));
    var hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
    var minutes = Math.floor((diff / (1000 * 60)) % 60);
    var seconds = Math.floor((diff / 1000) % 60);

    if (daysEl) daysEl.textContent = String(days).padStart(3, "0");
    if (hoursEl) hoursEl.textContent = String(hours).padStart(2, "0");
    if (minsEl) minsEl.textContent = String(minutes).padStart(2, "0");
    if (secsEl) secsEl.textContent = String(seconds).padStart(2, "0");
  }

  tick();
  setInterval(tick, 1000);
})();
</script>
