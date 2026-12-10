<script lang="ts">
  import * as Table from '$lib/components/ui/table'
  import * as Card from '$lib/components/ui/card'
  import * as Tabs from '$lib/components/ui/tabs'
  import Badge from '$lib/components/ui/badge/badge.svelte'
  import MobileTabSelect from '$lib/components/MobileTabSelect.svelte'

  let { data } = $props()

  // Derived so it resets to a valid game when the season changes; tabs still assign to it.
  let activeGame = $derived(data.gameStandings[0]?.game_id ?? '')

  const gameItems = $derived(
    data.gameStandings.map((g: { game_id: string; game_name: string }) => ({
      value: g.game_id,
      label: g.game_name,
    })),
  )

  function ordinal(n: number): string {
    const s = ['th', 'st', 'nd', 'rd']
    const v = n % 100
    return n + (s[(v - 20) % 10] ?? s[v] ?? s[0])
  }

  // Pad the newest-first positions out to exactly 4 slots; null slots render as an em dash.
  function lastFour(positions: number[]): (number | null)[] {
    const slots: (number | null)[] = positions.map((p) => (p && p > 0 ? p : null))
    while (slots.length < 4) slots.push(null)
    return slots.slice(0, 4)
  }

  // Parse the 'YYYY-MM-DD' dues date as a local day to avoid a UTC off-by-one.
  function formatDate(date: string): string {
    const [y, m, d] = date.slice(0, 10).split('-').map(Number)
    return new Date(y, m - 1, d).toLocaleDateString('en-US', { month: 'short', day: 'numeric' })
  }
</script>

<div class="flex flex-col gap-10">
  <Card.Root>
    <Card.Header>
      <Card.Title>Standings</Card.Title>
    </Card.Header>
    <Card.Content>
      <Table.Root>
        <Table.Header>
          <Table.Row>
            <Table.Head class="w-12">Rank</Table.Head>
            <Table.Head>Player</Table.Head>
            <Table.Head class="text-right">Games Played</Table.Head>
            <Table.Head class="text-right">Points</Table.Head>
            <Table.Head>Last 4</Table.Head>
            <Table.Head class="text-right">Games Chosen</Table.Head>
            <Table.Head class="text-right">Dues</Table.Head>
          </Table.Row>
        </Table.Header>
        <Table.Body>
          {#each data.standings as standing, i (standing.player_id)}
            <Table.Row>
              <Table.Cell class="font-medium">{i + 1}</Table.Cell>
              <Table.Cell>{standing.player_name}</Table.Cell>
              <Table.Cell class="text-right">{standing.games_played}</Table.Cell>
              <Table.Cell class="text-right">{standing.standings_points}</Table.Cell>
              <Table.Cell>
                <div class="flex gap-1">
                  {#each lastFour(standing.last_positions) as pos, idx (idx)}
                    <Badge variant="secondary" class="tabular-nums">
                      {pos != null ? ordinal(pos) : '—'}
                    </Badge>
                  {/each}
                </div>
              </Table.Cell>
              <Table.Cell class="text-right">{standing.games_chosen}</Table.Cell>
              <Table.Cell class="text-right">
                {standing.date_paid ? formatDate(standing.date_paid) : '—'}
              </Table.Cell>
            </Table.Row>
          {:else}
            <Table.Row>
              <Table.Cell colspan={7} class="h-24 text-center">No standings yet.</Table.Cell>
            </Table.Row>
          {/each}
        </Table.Body>
      </Table.Root>
    </Card.Content>
  </Card.Root>

  {#if data.gameStandings.length > 0}
    <Card.Root>
      <Card.Header>
        <Card.Title>Standings by Game</Card.Title>
      </Card.Header>
      <Card.Content>
        <Tabs.Root bind:value={activeGame} class="gap-6">
          <MobileTabSelect bind:value={activeGame} items={gameItems} />
          <Tabs.List class="hidden sm:inline-flex">
            {#each data.gameStandings as game (game.game_id)}
              <Tabs.Trigger value={game.game_id}>{game.game_name}</Tabs.Trigger>
            {/each}
          </Tabs.List>
          {#each data.gameStandings as game (game.game_id)}
            <Tabs.Content value={game.game_id}>
              <Table.Root>
                <Table.Header>
                  <Table.Row>
                    <Table.Head class="w-12">Rank</Table.Head>
                    <Table.Head>Player</Table.Head>
                    <Table.Head class="text-right">Times Played</Table.Head>
                    <Table.Head class="text-right">Points</Table.Head>
                  </Table.Row>
                </Table.Header>
                <Table.Body>
                  {#each game.rows as row, i (row.player_id)}
                    <Table.Row>
                      <Table.Cell class="font-medium">{i + 1}</Table.Cell>
                      <Table.Cell>{row.player_name}</Table.Cell>
                      <Table.Cell class="text-right">{row.games_played}</Table.Cell>
                      <Table.Cell class="text-right">{row.standings_points}</Table.Cell>
                    </Table.Row>
                  {/each}
                </Table.Body>
              </Table.Root>
            </Tabs.Content>
          {/each}
        </Tabs.Root>
      </Card.Content>
    </Card.Root>
  {/if}
</div>
