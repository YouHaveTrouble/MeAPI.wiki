# /

Basic html with endpoint list. This page is planned to reworked soon to provide api version and active endpoint list.

# /online/

Method: `GET`

Returns `application/json`

<details>
<summary>Example data:</summary>
<pre><code>
{
  "discord": "DO_NOT_DISTURB",
  "steam": {
    "game": null,
    "status": "ONLINE"
  }
}
</code></pre>
</details>

# /games/ffxiv/

Method: `GET`

Returns `application/json`

<details><summary>Example data:</summary>
<pre><code>
{
  "server": "Cerberus",
  "jobs": [
    {
      "level": 41,
      "name": "gladiator / paladin"
    },
    {
      "level": 65,
      "name": "marauder / warrior"
    },
    {
      "level": 60,
      "name": "dark knight / dark knight"
    },
    {
      "level": 90,
      "name": "gunbreaker / gunbreaker"
    },
    {
      "level": 54,
      "name": "conjurer / white mage"
    },
    {
      "level": 60,
      "name": "arcanist / scholar"
    },
    {
      "level": 90,
      "name": "astrologian / astrologian"
    },
    {
      "level": 70,
      "name": "sage / sage"
    },
    {
      "level": 60,
      "name": "pugilist / monk"
    },
    {
      "level": 34,
      "name": "lancer / dragoon"
    },
    {
      "level": 24,
      "name": "rogue / ninja"
    },
    {
      "level": 60,
      "name": "samurai / samurai"
    },
    {
      "level": 70,
      "name": "reaper / reaper"
    },
    {
      "level": 90,
      "name": "archer / bard"
    },
    {
      "level": 60,
      "name": "machinist / machinist"
    },
    {
      "level": 60,
      "name": "dancer / dancer"
    },
    {
      "level": 43,
      "name": "thaumaturge / black mage"
    },
    {
      "level": 60,
      "name": "arcanist / summoner"
    },
    {
      "level": 61,
      "name": "red mage / red mage"
    },
    {
      "level": 13,
      "name": "blue mage / blue mage"
    },
    {
      "level": 78,
      "name": "carpenter / carpenter"
    },
    {
      "level": 3,
      "name": "blacksmith / blacksmith"
    },
    {
      "level": 3,
      "name": "armorer / armorer"
    },
    {
      "level": 0,
      "name": "goldsmith / goldsmith"
    },
    {
      "level": 0,
      "name": "leatherworker / leatherworker"
    },
    {
      "level": 0,
      "name": "weaver / weaver"
    },
    {
      "level": 4,
      "name": "alchemist / alchemist"
    },
    {
      "level": 3,
      "name": "culinarian / culinarian"
    },
    {
      "level": 22,
      "name": "miner / miner"
    },
    {
      "level": 90,
      "name": "botanist / botanist"
    },
    {
      "level": 8,
      "name": "fisher / fisher"
    }
  ],
  "name": "Laila Baila",
  "datacenter": "Chaos",
  "portrait_url": "https://img2.finalfantasyxiv.com/f/65dab1b3561bed1095cf5ab61b1a9bee_777c57311d510ca65dac3c1077dee435fl0_640x873.jpg?1674989955"
}
</code></pre>
