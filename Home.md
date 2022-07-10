### API games endpoint

Consider using the following fields:

- artworks
- similar_games
- remakes
- remasters
- standalone_expansions
- dlcs
- game_modes
- external_games
- aggregated_rating
- involved_companies
- summary
- genres
- slug
- videos
- websites


Consider using 1080p image for cover.

### Not working properly

```python
# Full list is available here: https://api-docs.igdb.com/#game-enums
# Does not seem to work properly
STATUS_RELEASED = 0
STATUS_ALPHA = 2
STATUS_BETA = 3
STATUS_EARLY_ACCESS = 4

GAME_STATUSES = (STATUS_RELEASED, STATUS_ALPHA, STATUS_BETA, STATUS_EARLY_ACCESS)
```

### Commands to create a DB user

```sql
CREATE USER 'games'@'10.%' IDENTIFIED BY 'password';
GRANT ALL ON `games`.* to 'games'@'10.%';
FLUSH PRIVILEGES;
```