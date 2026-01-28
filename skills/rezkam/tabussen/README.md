# Tabussen Trip Planner Skill

A Claude Code skill for planning public transport journeys in Västerbotten, Sweden using Tabussen/Ultra (Länstrafiken Västerbotten).

## Quick Setup

1. **Get API Key**
   - Register at https://developer.trafiklab.se
   - Create a project and add "ResRobot v2.1" API
   - Copy your API key

2. **Set Environment Variable**
   ```bash
   export RESROBOT_API_KEY="your-api-key-here"
   ```

3. **Make Scripts Executable**
   ```bash
   chmod +x search-location.sh journey.sh
   ```

## Usage

### Search for Stops
```bash
./search-location.sh "Vasaplan?"        # Fuzzy search
./search-location.sh "Umeå Vasaplan"    # Exact search
```

### Plan Journey
```bash
./journey.sh 740066252 740025841                   # Now
./journey.sh 740066252 740025841 "08:30"           # Today 08:30
./journey.sh 740066252 740025841 "tomorrow 09:00"  # Tomorrow
./journey.sh 740066252 740025841 "18:00" arrive    # Arrive by 18:00
```

## Files

- `SKILL.md` - Full skill documentation for Claude
- `search-location.sh` - Stop lookup script
- `journey.sh` - Journey planning script
- `README.md` - This file

## Coverage

- **Ultra** - Umeå local bus traffic
- **Länstrafiken Västerbotten** - Regional buses
- Connections to other Swedish regions
- Train connections

## Dependencies

- `curl` - HTTP requests
- `jq` - JSON parsing
- `bash` - Shell scripting

## License

MIT
