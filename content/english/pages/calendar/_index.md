---
title: "Calendar"
description: "Come see what we're up to!"
draft: false
bg_image: "images/featue-bg.jpg"
layout: "single"
---

  <style>
    #calendar {
      max-width: 1200px;
      margin: 00px auto;
      font-family: Arial, Helvetica Neue, Helvetica, sans-serif;
      font-size: 14px;
    }
    .calendar-subscribe {
      max-width: 1200px;
      margin: 2rem auto 0;
      padding: 1.5rem;
      text-align: center;
      background: #f5f5f5;
      border-radius: 6px;
    }
    .calendar-subscribe h2 {
      margin-top: 0;
    }
    .calendar-subscribe-actions {
      margin-top: 1rem;
    }
    .calendar-subscribe-actions .btn {
      margin-bottom: .75rem;
    }
    .calendar-subscribe-help {
      margin-bottom: .5rem;
    }
    .calendar-subscribe-status {
      min-height: 1.5em;
      margin: 0;
      color: #333;
      font-weight: 500;
      overflow-wrap: anywhere;
    }
    #calendar [role='list'][aria-label='Events'] [role='listitem'] > a > div:last-child > div {
      width: auto;
      white-space: normal;
      overflow: visible;
      overflow-wrap: anywhere;
    }
    @media (max-width: 767px) {
      #calendar [role='table'] { min-width: 650px; }
    }
    #event-details {
      max-width: 500px;
      width: 90%;
      border: 1px solid #ccc;
      border-radius: 6px;
      padding: 1.5em;
    }
    #event-details h3 { margin-top: 0; }
    #event-details .when, #event-details .where { margin: 0 0 .5em; color: #555; }
    #event-details .description { overflow-wrap: anywhere; }
  </style>

<!-- 
<script src='https://cdn.jsdelivr.net/npm/dompurify@3.5.0/dist/purify.min.js'></script>
<link href='https://cdn.jsdelivr.net/npm/fullcalendar@7.1.5/skeleton.css' rel='stylesheet' />
<link href='https://cdn.jsdelivr.net/npm/fullcalendar@7.1.5/themes/classic/theme.css' rel='stylesheet' />
<link href='https://cdn.jsdelivr.net/npm/fullcalendar@7.1.5/themes/classic/palette.css' rel='stylesheet' />
<script src='https://cdn.jsdelivr.net/npm/fullcalendar@7.1.5/all/global.js'></script>
<script src='https://cdn.jsdelivr.net/npm/fullcalendar@7.1.5/themes/classic/global.js'></script>
<script src='https://cdn.jsdelivr.net/npm/@fullcalendar/google-calendar@7.1.5/global.js'></script>
<script src='https://github.com/mozilla-comm/ical.js/releases/download/v2.2.1/ical.es5.min.cjs'></script>
<script src='https://cdn.jsdelivr.net/npm/@fullcalendar/icalendar@7.1.5/global.js'></script>
-->
<link href='/plugins/calendar/fullcalendar@7.1.5/skeleton.css' rel='stylesheet' />
<link href='/plugins/calendar/fullcalendar@7.1.5/themes/classic/theme.css' rel='stylesheet' />
<link href='/plugins/calendar/fullcalendar@7.1.5/themes/classic/palette.css' rel='stylesheet' />
<script src='/plugins/calendar/fullcalendar@7.1.5/all.global.min.js'></script>
<script src='/plugins/calendar/fullcalendar@7.1.5/themes/classic/global.min.js'></script>
<script src='/plugins/calendar/fullcalendar@7.1.5/google-calendar/global.min.js'></script>
<script src='/plugins/calendar/ical.es5.min.cjs'></script>
<script src='/plugins/calendar/dompurify@3.5.0/purify.min.js'></script>
<script src='/plugins/calendar/fullcalendar@7.1.5/icalendar/global.min.js'></script>
<script>
  document.addEventListener('DOMContentLoaded', function() {
    var calendarFeedUrl = 'https://events.pawprintprototyping.org/feed/instance/ics';
    var calendarSubscriptionUrl = 'https://pawprintprototyping.org/calendar.ics';
    var isMobile = window.matchMedia('(max-width: 767px)').matches;
    var calendarEl = document.getElementById('calendar');
    var calendar = new FullCalendar.Calendar(calendarEl, {
      googleCalendarApiKey: 'AIzaSyBmOg1FO-pHqTIxoje9UPZJF5F9PcDcUgQ',
      initialView: isMobile ? 'listMonth' : 'dayGridMonth',
      headerToolbar: isMobile ? {
        left: 'prev,next',
        center: 'title',
        right: 'today'
      } : {
        left: 'prev,next today',
        center: 'title',
        right: 'dayGridMonth,timeGridWeek,timeGridDay'
      },
      footerToolbar: isMobile ? {
        center: 'listMonth,dayGridMonth'
      } : false,
      views: {
        listMonth: { buttonText: 'List' },
        dayGridMonth: { buttonText: 'Month' }
      },
      height: 'auto',
      eventClick: function(info) {
        // Google event URLs lead to a Google login page for anonymous visitors,
        // so show the details we already have in a dialog instead.
        var url = info.event.url || '';
        if (!/^https:\/\/(www\.)?google\.com\//.test(url)) return;
        info.jsEvent.preventDefault();
        var ev = info.event, props = ev.extendedProps || {};
        var dlg = document.getElementById('event-details');
        dlg.querySelector('h3').textContent = ev.title;
        var opts = ev.allDay ? { dateStyle: 'full' } : { dateStyle: 'full', timeStyle: 'short' };
        var when = ev.start ? ev.start.toLocaleString([], opts) : '';
        if (ev.end && !ev.allDay) when += ' \u2013 ' + ev.end.toLocaleString([], { timeStyle: 'short' });
        dlg.querySelector('.when').textContent = when;
        dlg.querySelector('.where').textContent = props.location || '';
        // Descriptions may contain HTML; sanitize before inserting.
        var desc = props.description || '';
        if (!/<[a-z][\s\S]*>/i.test(desc)) desc = desc.replace(/\n/g, '<br>'); // plain text
        dlg.querySelector('.description').innerHTML = DOMPurify.sanitize(desc);
        dlg.showModal();
      },
      eventSources: [
          {
            url: calendarFeedUrl,
            format: 'ics'
          },
          {
            googleCalendarId: 'c_qigb0skvbv9oqi06m52911jrkg@group.calendar.google.com'
          },
          {
            googleCalendarId: 'c_5dfa9108dd981cfa8cc9561bf8fa21e7d17e3ba6bdadb1d6e0a06b1f6f681842@group.calendar.google.com'
          }
      ]
    });
    calendar.render();
    var copyButton = document.getElementById('copy-calendar-feed');
    var copyStatus = document.getElementById('calendar-subscribe-status');
    copyButton.addEventListener('click', function() {
      var copyWithFallback = function() {
        var field = document.createElement('textarea');
        field.value = calendarSubscriptionUrl;
        field.setAttribute('readonly', '');
        field.style.position = 'fixed';
        field.style.opacity = '0';
        document.body.appendChild(field);
        field.select();
        var copied = document.execCommand('copy');
        document.body.removeChild(field);
        return copied;
      };
      var copyPromise = navigator.clipboard && window.isSecureContext
        ? navigator.clipboard.writeText(calendarSubscriptionUrl)
        : Promise.reject();
      copyPromise
        .then(function() {
          copyStatus.textContent = 'Subscription link copied.';
        })
        .catch(function() {
          if (copyWithFallback()) {
            copyStatus.textContent = 'Subscription link copied.';
          } else {
            copyStatus.textContent = 'Copy this subscription URL: ' + calendarSubscriptionUrl;
          }
        });
    });
  });
</script>
</head>
<body>
  <div class='table-responsive'>
    <div id='calendar'></div>
  </div>
  <section class='calendar-subscribe' aria-labelledby='calendar-subscribe-title'>
    <h2 id='calendar-subscribe-title'>Subscribe to our calendar</h2>
    <p>See upcoming Pawprint events in your calendar automatically.</p>
    <div class='calendar-subscribe-actions row'>
      <div class='col-sm-4'>
        <a class='btn btn-main btn-icon btn-round btn-block' href='webcal://pawprintprototyping.org/calendar.ics'>
          <i class='fas fa-calendar-plus' aria-hidden='true'></i>
          <span>Open in calendar app</span>
        </a>
      </div>
      <div class='col-sm-4'>
        <a class='btn btn-main btn-icon btn-round btn-block' href='https://calendar.google.com/calendar/render?cid=webcal%3A%2F%2Fpawprintprototyping.org%2Fcalendar.ics' target='_blank' rel='noopener'>
          <i class='fab fa-google' aria-hidden='true'></i>
          <span>Add to Google Calendar</span>
        </a>
      </div>
      <div class='col-sm-4'>
        <button class='btn btn-main btn-icon btn-round btn-block' id='copy-calendar-feed' type='button'>
          <i class='fas fa-link' aria-hidden='true'></i>
          <span>Copy subscription link</span>
        </button>
      </div>
    </div>
    <p class='calendar-subscribe-help'>For <a href="https://support.microsoft.com/en-us/outlook/import-or-subscribe-to-a-calendar-in-outlook-com-or-outlook-on-the-web">Outlook</a> and other iCal compatible software, copy the subscription link and add it as a calendar subscription from that URL.</p>
    <p class='calendar-subscribe-status' id='calendar-subscribe-status' role='status' aria-live='polite'></p>
  </section>
  <dialog id='event-details'>
    <h3></h3>
    <p class='when'></p>
    <p class='where'></p>
    <div class='description'></div>
    <form method='dialog'><button>Close</button></form>
  </dialog>
</html>
