# Streaming Service Decision Paralysis

A blockchain-based tracking system for documenting the modern dilemma of spending more time choosing content than actually watching it.

## Overview

This project uses Clarity smart contracts on the Stacks blockchain to track and analyze streaming service browsing behavior. It provides transparent, immutable records of the time spent scrolling through streaming catalogs versus actual viewing time, as well as the tendency to rewatch comfort shows instead of exploring new content.

## Problem Statement

In the era of unlimited streaming content, users often experience decision paralysis:
- Spending 30+ minutes browsing before settling on something to watch
- Frequently giving up and going to bed instead of watching anything
- Defaulting to rewatching familiar comfort shows (The Office, Friends, etc.) rather than trying new content

This project quantifies these behaviors on-chain, creating a permanent record of streaming habits.

## Smart Contracts

### 1. browse-to-sleep-timer

Tracks the phenomenon of browsing streaming services until giving up and going to bed.

**Key Features:**
- Record browsing session start times
- Track duration of browsing sessions
- Mark sessions that ended without watching content
- Calculate total time wasted browsing
- Generate statistics on browsing-to-sleep patterns
- Maintain user-specific browsing history

**Use Cases:**
- Personal accountability for time management
- Data collection for behavioral research
- Gamification of better viewing habits

### 2. rewatch-comfort-show-frequency

Monitors the frequency of rewatching familiar shows versus watching new content.

**Key Features:**
- Log comfort show rewatches (Office, Friends, Parks & Rec, etc.)
- Track new content viewing attempts
- Calculate rewatch-to-new-content ratios
- Identify most frequently rewatched shows
- Generate personal viewing pattern analytics
- Set and monitor new content goals

**Use Cases:**
- Understanding personal viewing preferences
- Encouraging content diversity
- Tracking progress in exploring new shows

## Technical Architecture

### Blockchain: Stacks
- **Language:** Clarity
- **Network:** Stacks blockchain (Bitcoin-anchored)
- **Testing:** Clarinet development environment

### Data Structure

Both contracts maintain:
- User session records
- Temporal data (timestamps, durations)
- Aggregated statistics
- Historical activity logs

### Security Features

- User-specific data isolation
- Read-only functions for data queries
- Protected write functions with ownership validation
- Immutable historical records

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Stacks wallet for blockchain interaction
- Node.js for running tests

### Installation

```bash
# Clone the repository
git clone https://github.com/ameerat336-source/Streaming-Service-Decision-Paralysis.git

# Navigate to project directory
cd Streaming-Service-Decision-Paralysis

# Check contract syntax
clarinet check

# Run tests
clarinet test
```

### Deployment

```bash
# Deploy to testnet
clarinet deploy --testnet

# Deploy to mainnet
clarinet deploy --mainnet
```

## Usage Examples

### Recording a Browse-to-Sleep Session

```clarity
;; Start a browsing session
(contract-call? .browse-to-sleep-timer start-session)

;; End session without watching (went to bed)
(contract-call? .browse-to-sleep-timer end-session-no-watch u45) ;; 45 minutes browsing
```

### Logging Comfort Show Rewatch

```clarity
;; Log rewatching The Office
(contract-call? .rewatch-comfort-show-frequency log-rewatch "The Office" u22) ;; Season 2, Episode 2

;; Log watching new content
(contract-call? .rewatch-comfort-show-frequency log-new-content "Breaking Bad" u1) ;; Season 1, Episode 1
```

## Development

### Project Structure

```
.
├── contracts/
│   ├── browse-to-sleep-timer.clar
│   └── rewatch-comfort-show-frequency.clar
├── tests/
│   ├── browse-to-sleep-timer.test.ts
│   └── rewatch-comfort-show-frequency.test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
└── README.md
```

### Testing

Run comprehensive test suite:

```bash
npm test
```

### Code Quality

```bash
# Check contract syntax
clarinet check

# Format code
npm run format
```

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes with co-author attribution
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Future Enhancements

- Mobile app integration for automatic tracking
- Social features (compare stats with friends)
- NFT rewards for achieving viewing goals
- Integration with streaming service APIs
- Machine learning predictions for optimal viewing times
- Gamification with challenges and achievements

## License

MIT License - See LICENSE file for details

## Acknowledgments

- Built with [Clarinet](https://github.com/hirosystems/clarinet)
- Powered by [Stacks blockchain](https://www.stacks.co/)
- Inspired by everyone who has spent 45 minutes choosing a show, then watched The Office for the hundredth time

## Contact

**Project Link:** https://github.com/ameerat336-source/Streaming-Service-Decision-Paralysis

---

*Remember: The first step to solving a problem is admitting you have one. Let's make our streaming habits transparent.*
