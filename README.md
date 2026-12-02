# Saturation Occupancy

A phone web app for measuring the saturation flow at a traffic-signal stop line,
one lane at a time. It works like the Speed Survey app: big buttons you tap at
the roadside, results worked out for you.

## How to use

1. **Create a project.** Enter the site name and tap **Create project**. The site
   name is what the project is saved under, and it names the exported CSV file.
   Saved projects are listed on the home screen and can be reopened at any time
   to add more samples.
2. **Pick the phase and lane** (phase A–Z, lane 1–12).
3. **Take a sample.** While the queue is waiting at red, tap **Take a sample**.
   - Tap **START OF GREEN** the moment the signal turns green. It disappears and
     two buttons take its place.
   - Tap **CAR** as the back of each car crosses the stop line.
   - Tap **LAST CAR** as the back of the last car in the queue crosses.
   - **Undo last car** removes a mistaken tap. **Cancel sample** throws the sample away.
   - Buttons register on touch-down, not release, and the screen stays awake.
4. Each sample is saved straight away and shows its result. Tap **Next sample**
   for the next cycle, or **Done** to go back to the project.
5. **Review.** For the selected phase and lane you see every sample with its
   saturation figure and start-up lost time, plus the averages. Tap a sample for
   its full working, or **Delete** to remove it. The **All phases and lanes**
   table summarises everything; tap a row to jump to it.
6. **Units.** Show saturation as veh/s, s/veh or veh/h.
7. **Export.** **Send** opens the share sheet (Mail, Messages, Save to Files) with
   a text summary and a CSV. **Download CSV** and **Copy results** are also there.

## The calculation

For each sample, `t₁ … tₙ` are the times from start of green to the back of
each car crossing the stop line.

- The first 3 cars are left out, and a sample needs at least 6 cars.
- Saturated time runs from the back of car 3 (third CAR tap) to the back of the
  last car (LAST CAR tap): `tₙ − t₃`.
- Sample headway `h = (tₙ − t₃) / (n − 3)` seconds per vehicle.
  Saturation flow is `1/h` veh/s, or `3600/h` veh/h.

For each phase and lane:

- **Average headway** `H` pools the samples: total saturated time ÷ total
  saturated cars, so longer queues count for more.
- For each sample, the time the cars should have taken to clear, including the
  first 3 cars, is `n × H`, and **start-up lost time** = `tₙ − n × H`.
- **Average start-up lost time** is the mean of the samples' lost times.

Because `H` changes as samples are added or deleted, each sample's lost time is
recalculated too.

## Installing on an iPhone

`docs/` is the whole app. Host it on any HTTPS static host, for example GitHub
Pages (Settings → Pages → deploy from a branch, folder `/docs`; needs a public
repo or a paid GitHub plan) or Netlify Drop (drag the `docs` folder onto
app.netlify.com/drop). Open the address in Safari, then **Share → Add to Home
Screen**. It then opens full-screen, works without signal, and keeps projects on
the phone. Projects live in Safari's storage for that site, so send anything
important rather than relying on the phone alone.
