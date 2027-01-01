---
title: tickets
layout: default
permalink: /tickets.html
---
<style>
  .tickets-section {
    max-width: 960px;
    margin: 1.5rem auto;
    font-family: inherit;
  }

  .top-cta-wrap {
    text-align: center;
    margin-bottom: 1.75rem;
  }

  .buy-tickets-cta {
    display: inline-block;
    padding: 0.95rem 2.25rem;
    background-color: #d92b2b;
    color: #ffffff;
    font-size: 1.15rem;
    font-weight: 700;
    text-decoration: none;
    border: 2px solid #9e1b1b;
    border-radius: 8px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.16);
    transition: transform 0.12s ease, background-color 0.15s ease;
  }

  .buy-tickets-cta:hover,
  .buy-tickets-cta:focus-visible {
    background-color: #b82020;
    transform: translateY(-1px);
    outline: 3px solid #ffd166;
    outline-offset: 2px;
  }

  .table-scroll {
    width: 100%;
    overflow-x: auto;
    border: 2px solid #343a40;
    border-radius: 8px;
    background-color: #ffffff;
  }

  table.delineated-tickets {
    width: 100%;
    border-collapse: collapse;
    min-width: 660px;
    text-align: left;
  }

  .delineated-tickets th,
  .delineated-tickets td {
    padding: 1rem 1.15rem;
    border: 1px solid #adb5bd;
    vertical-align: top;
  }

  .delineated-tickets thead th {
    background-color: #212529;
    color: #ffffff;
    font-size: 0.9rem;
    font-weight: 700;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    border-color: #212529;
  }

  .delineated-tickets tbody tr:nth-child(even) {
    background-color: #f8f9fa;
  }

  .delineated-tickets tbody tr:hover {
    background-color: #eef4ff;
  }

  .tier-title {
    font-weight: 700;
    font-size: 1.05rem;
    color: #111315;
  }

  .tier-sub {
    display: inline-block;
    margin-top: 0.25rem;
    font-size: 0.85rem;
    color: #495057;
  }

  .tier-desc p {
    margin: 0 0 0.6rem;
    color: #212529;
  }

  .tier-desc p:last-child {
    margin-bottom: 0;
  }

  .tier-price {
    font-weight: 700;
    font-size: 1.15rem;
    color: #111315;
    white-space: nowrap;
  }
</style>

<div class="tickets-section">
  <div class="top-cta-wrap">
    <a
      class="buy-tickets-cta"
      href="https://buy.events.com/r/en_US/event/1121634/details"
      target="_blank"
      rel="noopener noreferrer"
    >
      Buy Tickets
    </a>
  </div>

  <div class="table-scroll">
    <table class="delineated-tickets">
      <thead>
        <tr>
          <th scope="col">Ticket Tier</th>
          <th scope="col">Details &amp; Check-In</th>
          <th scope="col">Price</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>
            <span class="tier-title">Weekend Pass</span><br />
            <span class="tier-sub">Both days</span>
          </td>
          <td class="tier-desc">
            <p>This weekend pass gives you unlimited entry to the event on both days, a custom lanyard, and access to all events.</p>
            <p>This includes: the movie theater, artists' alley, stage area, workshops, art gallery, and more. When you check in, the desk will give you your items.</p>
          </td>
          <td class="tier-price">$51.95</td>
        </tr>

        <tr>
          <td>
            <span class="tier-title">Children under 10 ticket</span><br />
            <span class="tier-sub">Ages under 10 &bull; Both days</span>
          </td>
          <td class="tier-desc">
            <p>Children under 10 years old get in free on both days. This is because kids deserve to have fun.</p>
            <p>Please check in with your children on the day of, so we can tally and give them either a wristband or a hand stamp.</p>
          </td>
          <td class="tier-price">$0.00</td>
        </tr>

        <tr>
          <td>
            <span class="tier-title">Day Pass</span><br />
            <span class="tier-sub">Single-day entry</span>
          </td>
          <td class="tier-desc">
            <p>This day pass gives you access to our event, including its events, from opening to closing. Your ticket will be scanned at the entrance, and you will either get a wristband or a hand stamp.</p>
            <p>This includes: movie theater, stage area, artists' alley, and more.</p>
          </td>
          <td class="tier-price">$30.95</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
