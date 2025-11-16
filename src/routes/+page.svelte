<script lang="ts" style="background-color: black;">
  let eventCode = $state("");
  // List of matches
  let matches = $state([]);

  // Asyn function to fetch match data based on the event code provided by the user.
  async function fetchEventData() {
    //Doesn't return anythign if the event code is empty, other wise, it returns the information based on the event code provided by the user.
    if (!eventCode) {
      matches = [];
      return;
    } else {
      const url = `https://api.statbotics.io/v3/matches?event=${eventCode}`;
      //Fetch data from the url
      const res = await fetch(url);
      const data = await res.json();
      // Sort the data to be ordered by the time.
      data.sort((a, b) => (a.time || 0) - (b.time || 0));
      matches = data;
    }
  }
  // Function to format the time from unix seconds to a readable format.
  function formatTime(time: number) {
    const date = new Date(time * 1000);
    return date.toLocaleString();
  }
</script>

<main>
  <h1>FRC MATCH LOOKUP</h1>
  <h2>Matches for {eventCode}</h2>
  <!-- Input box -->
  <input
    bind:value={eventCode}
    placeholder="Enter event code: (e.g. 2023njski)"
  />
  <!-- Button -->
  <button on:click={fetchEventData}>Enter</button>
  <!-- Functionality for the table with the data -->
  <section>
    {#each matches as m}
      <div class="card">
        <div class="match-title">{m.key}</div>
        <div class="match-name">{m.match_name}</div>
        <div class="match-time">{formatTime(m.time)}</div>
        <hr />
        <table class="stats-table">
          <thead>
            <tr>
              <th>Alliance</th><th>Auto Score</th><th>Teleop Score</th>
              <th>Endgame Score</th><th>Fouls</th>
              <th>Total Score</th><th>Pred EPA</th><th>Tiebreaker Points</th>
            </tr>
          </thead>
          <tbody>
            <tr class="row-red">
              <td>Red</td>
              <td>{m.result.red_auto_points ?? "null"}</td>
              <td>{m.result.red_teleop_points ?? "null"}</td>
              <td>{m.result.red_endgame_points ?? "null"}</td>
              <td
                >{m.result.red_score != null && m.result.red_no_foul != null
                  ? m.result.red_score - m.result.red_no_foul
                  : "null"}</td
              >
              <td>{m.result.red_score ?? "null"}</td>
              <td>{m.pred?.red_score?.toFixed(2) ?? "null"}</td>
              <td>{m.result.red_tiebreaker_points ?? "null"}</td>
            </tr>
            <tr class="row-blue">
              <td>Blue</td>
              <td>{m.result.blue_auto_points ?? "null"}</td>
              <td>{m.result.blue_teleop_points ?? "null"}</td>
              <td>{m.result.blue_endgame_points ?? "null"}</td>
              <td>{m.result.blue_tiebreaker_points ?? "null"}</td>
              <td
                >{m.result.blue_score != null && m.result.blue_no_foul != null
                  ? m.result.blue_score - m.result.blue_no_foul
                  : "null"}</td
              >
              <td>{m.result.blue_score ?? "null"}</td>
              <td>{m.pred?.blue_score?.toFixed(2) ?? "null"}</td>
            </tr>
          </tbody>
        </table>
        <div class="teams-list">
          <div class="teams-column red">
            {#if m.result && m.result.winner === "red"}
              <h3 class="team-label red-label">Red Alliance(winner)</h3>
            {:else}
              <h3 class="team-label red-label">Red Alliance</h3>
            {/if}
            {#each m.alliances.red.team_keys as team}
              <div class="team-box">{team}</div>
            {/each}
          </div>

          <div class="teams-column blue">
            {#if m.result && m.result.winner === "blue"}
              <h3 class="team-label blue-label">Blue Alliance(winner)</h3>
            {:else}
              <h3 class="team-label blue-label">Blue Alliance</h3>
            {/if}
            {#each m.alliances.blue.team_keys as team}
              <div class="team-box">{team}</div>
            {/each}
          </div>
        </div>
        <!-- Video container -->
        <div class="video-container">
          {#if m.video}
            <iframe
              width="350"
              height="230"
              src={"https://youtube.com/embed/" + m.video}
              allowfullscreen
            ></iframe>
          {:else}
            Video not available<br />
          {/if}
        </div>
      </div>
    {/each}
  </section>
</main>

<!-- Styling -->
<style>
  /* Global color */
  :global(body) {
    background: #262525;
  }
  /* For code inside the main block */
  main {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;

    background: #262525;
    color: #e5e5e5;
    font-family: Georgia
  }
  /* For each card */
  .card {
    max-width: 680px;
    width: 98%;
    margin: 1.5em auto;
    padding: 1.2em 2em;

    background: #171717;
    border: 2px solid #444;
    border-radius: 9px;
    box-shadow: 2px 4px 17px #000;
  }

  /* Styling for match title and name */
  .match-title,
  .match-name {
    text-align: center;
    font-size: 1.33em;
    font-weight: bold;
    color: #fff;
    letter-spacing: 2px;
    margin-bottom: 4px;
    font-family: Georgia
  }
  /* Styling for match time */
  .match-time {
    text-align: center;
    margin-bottom: 9px;
    font-size: 0.9em;
    color: #bbb;
    font-family: Georgia
  }
  /* Stylinf for the data table */
  .stats-table {
    margin: 0 auto 0.8em auto;
    width: 99%;
    border-collapse: collapse;
    font-size: 1em;
    font-family: Georgia
    color: #e7e7e7;
  }

  .stats-table th {
    border: 1.4px solid #555;
    padding: 7px 0;
    min-width: 55px;
    text-align: center;
  }
  .stats-table td {
    border: 1.4px solid #555;
    padding: 7px 0;
    min-width: 55px;
    text-align: center;
  }

  .row-red td {
    background: #3a1d1d;
    color: #ff6b6b;
    font-weight: bold;
  }

  .row-blue td {
    background: #1d233a;
    color: #7ab4ff;
    font-weight: bold;
  }

  .teams-list {
    display: flex;
    width: 55%;
    margin: 12px auto;
    justify-content: space-between;
  }

  .teams-column {
    display: flex;
    flex-direction: column;
    gap: 4px;
    width: 70px;
  }

  .teams-column.red .team-box {
    background: #602c2c;
    color: #ff8e8e;
    border-radius: 2px;
    text-align: center;
    font-weight: bold;
    padding: 3px;
  }

  .teams-column.blue .team-box {
    background: #293a60;
    color: #96bfff;
    border-radius: 2px;
    text-align: center;
    font-weight: bold;
    padding: 3px;
  }

  /* Styling for video container */

  .video-container {
    width: 98%;
    margin: 0 auto;
    border: 2px solid #444;
    height: 170px;

    border-radius: 8px;
    background: #111;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
  }
  /* Stlying for input box */

  input {
    background: #111;
    color: #fff;
    border: 1px solid #444;
    padding: 8px 12px;
    border-radius: 10px;
    font-size: 1rem;
    width: 250px;
    grid-row: auto;
  }
  /* Styling for button */
  button {
    background: #111;
    color: #fff;
    border: 1px solid #444;
    padding: 8px 12px;
    border-radius: 10px;
    font-size: 1rem;
    width: 80px;
    border-spacing: 50cap;
    grid-row: auto;
  }
</style>
