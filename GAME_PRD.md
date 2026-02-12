# Product Requirements Document (PRD)
## Good Mood Burger Hunter Game

**Version:** 1.0  
**Date:** February 2026  
**Status:** Development  
**Platform:** Web Browser (HTML5/Phaser.js)

---

## 1. Executive Summary

Good Mood Burger Hunter adalah sebuah casual game berbasis web yang menggabungkan gameplay sederhana dengan sistem reward/discount. Pemain mengontrol karakter "Good Mood" untuk mengumpulkan semua burger di dalam arena game. Setelah menyelesaikan level, pemain mendapatkan kode diskon random antara 10-20% yang dapat digunakan untuk transaksi berikutnya.

**Primary Use Case:** Engagement tool untuk customer dengan benefit gamification dan promotional discount.

---

## 2. Product Overview

### 2.1 Vision
Menciptakan pengalaman gaming yang menyenangkan dan engaging sekaligus memberikan insentif kepada pengguna melalui sistem diskon random.

### 2.2 Target Users
- **Primary:** Casual gamers, age 13+
- **Secondary:** Brand customers, promotional campaign participants
- **Tertiary:** Social media shareable content audience

### 2.3 Market Context
- Growing demand untuk gamified experiences dalam retail/F&B
- Mobile-first and web-first generation preferences
- Short-session gaming popularity

---

## 3. Functional Requirements

### 3.1 Core Gameplay Mechanics

#### 3.1.1 Game Loop
```
Start Game → Player Controls Character → Collect Burgers → 
Check Win Condition → Show Results → Generate Discount Code → 
Offer Play Again or Claim Reward
```

#### 3.1.2 Player Control
- **Input Method:** Keyboard (WASD keys OR Arrow Keys)
- **Movement:** Smooth continuous movement (not tile-based)
- **Speed:** Adjustable velocity for balanced difficulty
- **Boundaries:** Character cannot move outside game arena
- **Collision:** No collision with invisible walls, only arena boundaries

#### 3.1.3 Game Objects

**Character (Player)**
- Visual: Red circle with golden border (32x32 pixels)
- Position: Starts at center of map (400, 300)
- Physics: Arcade physics enabled
- Collision: World bounds collision enabled
- Velocity: 200 pixels/second max movement speed

**Burgers (Collectibles)**
- Visual: 🍔 emoji text (32px)
- Quantity: 20 burgers per game session
- Spawn: Random positions on map, minimum 80px from player start
- Collision Detection: Triggers when distance < 40px
- Behavior: Disappear when collected

**Game Arena**
- Dimensions: 800x600 pixels
- Boundary: World bounds (no wrapping)
- Grid: Visual 40px grid for reference
- Background: Light gray (#f0f0f0)

#### 3.1.4 Win Condition
- Collect ALL 20 burgers
- Triggers end game state
- Shows modal with results and discount code

#### 3.1.5 Game States
1. **READY** - Game loaded, waiting for start
2. **PLAYING** - Active gameplay, collecting burgers
3. **WON** - All burgers collected, showing results modal
4. **PAUSED** - Optional future feature

---

### 3.2 User Interface

#### 3.2.1 Game Screen
**Layout:** Split view
- Left: Game canvas (800x600)
- Right: Control panel/sidebar (320-400px)

**Game Canvas Components:**
- Grid background (40px tiles)
- Player character (center area)
- 20 burger tokens scattered
- No UI overlays on game area

#### 3.2.2 Control Sidebar
**Header:** Game title "🍔 Burger Hunter"

**Stats Section (Green gradient box)**
- 🍔 Burger Dimakan: [0/20]
- 🎯 Total Burger: 20
- ⏱️ Waktu: 0s (updates every second)
- Status: SIAP | BERMAIN | MENANG

**Buttons Section**
- Button 1: "🚀 Mulai" (Start Game)
- Button 2: "🔄 Reset" (Reset Game)
- States: Normal | Hover (lift animation) | Disabled

**Instructions Section**
- Gray background box
- Title: "📋 Cara Bermain"
- Instructions text (simplified)
- Keyboard layout visual
- Tips for gameplay

#### 3.2.3 Win Modal
**Trigger:** When playerScore === 20

**Modal Content:**
```
┌─────────────────────────────────────┐
│            🏆                        │
│        SELAMAT!                      │
│  Anda menang! 🎉                    │
│                                     │
│  Burger Dikumpulkan: 20             │
│  Waktu: XX detik                    │
│                                     │
│  ╔═══════════════════════════════╗ │
│  ║   DISKON 15%                  ║ │
│  ║ (animated pulse effect)       ║ │
│  ╚═══════════════════════════════╝ │
│                                     │
│  🎁 Kode Diskon:                    │
│  BURGER15 (clickable to copy)      │
│                                     │
│  [Mainkan Lagi]                     │
└─────────────────────────────────────┘
```

**Animations:**
- Slide-in effect with scale (0.8 → 1.0)
- Trophy 3D rotation effect
- Discount badge pulse animation
- Button hover effects

---

### 3.3 Discount System

#### 3.3.1 Discount Generation
- **Range:** 10% - 20% (inclusive)
- **Algorithm:** `Math.floor(Math.random() * 11) + 10`
- **Variance:** 11 possible values (10, 11, 12, ..., 20)
- **Frequency:** Generated once per win

#### 3.3.2 Discount Code Format
- **Pattern:** `BURGER[XX]` where XX is discount percentage
- **Examples:** BURGER10, BURGER15, BURGER20
- **Uniqueness:** Not required (same code can be generated multiple times)
- **Length:** 8-9 characters
- **Character Set:** Alphanumeric only

#### 3.3.3 Copy-to-Clipboard Feature
- Click on discount code to copy
- Success feedback: Text changes to "✓ Tersalin!"
- Revert to original after 1.5 seconds
- Fallback: Show tooltip if copy fails

#### 3.3.4 Tracking & Analytics (Future)
- Log generated codes
- Track win rate
- Monitor average game time
- Analyze discount code redemption

---

### 3.4 Game Statistics

#### 3.4.1 In-Game Metrics
- **Score:** Number of burgers collected (0-20)
- **Timer:** Elapsed time since game start (in seconds)
- **Completion Rate:** Percentage of burgers collected

#### 3.4.2 End-Game Metrics
- **Final Score:** Total burgers collected
- **Final Time:** Time taken to complete game
- **Discount:** Generated discount percentage
- **Code:** Generated discount code

#### 3.4.3 Display Locations
- Real-time stats: Sidebar stats box
- End-game stats: Win modal
- Score updates: Every burger collection
- Timer updates: Every second

---

## 4. Non-Functional Requirements

### 4.1 Technical Stack
- **Framework:** Phaser.js 3.55.2
- **Rendering:** WebGL (fallback: Canvas)
- **Physics:** Arcade Physics Engine
- **Audio:** Web Audio API (future: sound effects)
- **Storage:** LocalStorage (future: leaderboard)
- **Browser Support:** Chrome, Firefox, Safari, Edge (latest 2 versions)

### 4.2 Performance
- **FPS Target:** 60 FPS stable
- **Load Time:** < 2 seconds
- **Memory Usage:** < 50MB
- **Responsiveness:** Input lag < 50ms

### 4.3 Compatibility
- **Desktop:** Full support (1920x1080 and above)
- **Tablet:** Responsive, optimized for 768px+ width
- **Mobile:** Not primary (but should work on 375px+ width)
- **Keyboard:** WASD + Arrow Keys support
- **Future Input:** Mouse/Touch support

### 4.4 Accessibility
- **Keyboard Navigation:** Full game playable with keyboard
- **Color Contrast:** WCAG AA compliant
- **Font Size:** Readable at 800x600 resolution
- **Instructions:** Clear and simple (Indonesian + English future)

### 4.5 Security & Data Privacy
- **No Personal Data:** Game doesn't collect user info
- **No Server Calls:** Fully client-side game
- **Discount Codes:** Generated locally, not validated (backend integration future)
- **GDPR:** Compliant (no tracking without consent)

### 4.6 Scalability
- **Current:** Single player, local browser game
- **Future:** Multiplayer, backend integration, leaderboards

---

## 5. User Stories

### 5.1 Player Engagement
**As a** casual gamer  
**I want to** play a simple, fun game that doesn't require complex controls  
**So that** I can enjoy a quick gaming session during my free time  

**Acceptance Criteria:**
- [ ] Game loads within 3 seconds
- [ ] Controls are responsive and intuitive
- [ ] Average game session takes 2-5 minutes

### 5.2 Reward System
**As a** customer  
**I want to** earn a discount code by winning the game  
**So that** I'm motivated to play and engage with the brand  

**Acceptance Criteria:**
- [ ] Discount code is clearly displayed after winning
- [ ] Code can be easily copied to clipboard
- [ ] Code format is simple and memorable (BURGER + percentage)

### 5.3 Game Completion
**As a** player  
**I want to** know when I've completed the game and won  
**So that** I can claim my reward  

**Acceptance Criteria:**
- [ ] Win state triggers at exactly 20 burgers collected
- [ ] Modal shows with celebration animation
- [ ] Game cannot be "broken" by collecting burgers in different orders

### 5.4 Game Reset
**As a** player  
**I want to** reset the game and play again  
**So that** I can try to beat my previous time  

**Acceptance Criteria:**
- [ ] Reset button clears all progress
- [ ] All burgers reappear after reset
- [ ] Timer resets to 0
- [ ] Can play multiple sessions without refreshing page

---

## 6. Data Models

### 6.1 Game State
```javascript
{
  isRunning: boolean,
  isWon: boolean,
  playerScore: number,      // 0-20
  startTime: timestamp,
  elapsedTime: number,      // in seconds
  discount: number,         // 10-20
  discountCode: string,     // "BURGER15" format
  burgers: [
    {
      id: number,
      x: number,
      y: number,
      eaten: boolean,
      visual: "🍔"
    }
  ]
}
```

### 6.2 Game Config
```javascript
{
  gameWidth: 800,
  gameHeight: 600,
  gridSize: 40,
  tileSize: 40,
  playerStartX: 400,
  playerStartY: 300,
  playerRadius: 15,
  playerSpeed: 200,
  burgerCount: 20,
  discountMin: 10,
  discountMax: 20,
  collisionDistance: 40
}
```

---

## 7. User Flow

### 7.1 Happy Path
```
1. User opens game page
   ↓
2. Game loads with stats sidebar
   ↓
3. User clicks "Mulai" button
   ↓
4. Timer starts, burger collection begins
   ↓
5. User controls character with WASD/Arrows
   ↓
6. User collects burgers (one at a time or random order)
   ↓
7. Score updates in real-time (X/20 shown)
   ↓
8. User collects 20th burger
   ↓
9. Win modal appears with:
      - Celebration emoji
      - Time taken
      - Discount percentage
      - Copyable discount code
   ↓
10. User clicks "Mainkan Lagi"
    ↓
11. Game resets, user can play again
```

### 7.2 Alternative Paths
**A: User Quits Mid-Game**
- Click "Reset" button
- Game state clears
- Stats show 0/20

**B: User Wants Better Time**
- Click "Mainkan Lagi" after winning
- New game starts with fresh state
- Can try to beat previous time

---

## 8. Success Metrics

### 8.1 Engagement Metrics
- Average session duration: 3-5 minutes
- Play-again rate: > 40%
- Bounce rate: < 10%
- Complete game rate: 60%+

### 8.2 Technical Metrics
- Page load time: < 2 seconds
- FPS consistency: 60 FPS for 95%+ of session
- Error rate: < 0.1%
- Browser compatibility: 99%+

### 8.3 Reward Metrics
- Discount code generation: 100% of winners
- Copy success rate: > 95%
- Code redemption: Track via backend (future)

---

## 9. Future Enhancements

### 9.1 Phase 2
- [ ] Sound effects (burger collect, win chime)
- [ ] Difficulty levels (easy/medium/hard with more/fewer burgers)
- [ ] Leaderboard (local storage)
- [ ] Multiple game themes (pizza, donuts, etc.)

### 9.2 Phase 3
- [ ] Mobile touch support
- [ ] Multiplayer/competitive mode
- [ ] Achievements/badges system
- [ ] Social sharing (score/code)

### 9.3 Phase 4
- [ ] Backend integration for code validation
- [ ] User accounts and history
- [ ] In-game store (cosmetics)
- [ ] API integration with POS system

---

## 10. Constraints & Assumptions

### 10.1 Constraints
- Must be playable in modern browsers (no IE11 support)
- Cannot require user authentication
- File size should be < 1MB (including Phaser library)
- No external API calls (fully client-side)

### 10.2 Assumptions
- Users have keyboard input available
- Browser supports ES6 JavaScript
- WebGL support available
- LocalStorage not required for MVP

### 10.3 Out of Scope (MVP)
- Server-side discount code validation
- User accounts/authentication
- Backend leaderboard
- Mobile touch optimization
- Sound effects (basic beeps only)
- Analytics integration

---

## 11. Timeline & Milestones

| Milestone | Target Date | Status |
|-----------|------------|--------|
| MVP (Core game) | Feb 2026 | In Progress |
| Beta Testing | Feb 2026 | Pending |
| Phase 2 Features | Mar 2026 | Planned |
| Phase 3 Features | Apr 2026 | Planned |

---

## 12. Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| Browser compatibility issues | Medium | High | Test on Chrome, Firefox, Safari |
| Performance on low-end devices | Medium | Medium | Optimize physics, reduce particle effects |
| User confusion with controls | Low | Low | Clear on-screen instructions |
| Discount code not copying | Low | Medium | Provide manual copy field |
| Phaser.js library breaks | Low | High | Use CDN with fallback, vendor lock-in minimal |

---

## 13. Glossary

| Term | Definition |
|------|-----------|
| Burger | Collectible game object, visual: 🍔 emoji |
| Discount Code | Promotional code in format BURGER[XX] |
| Arena | 800x600px game play area |
| Collision | Detection when player distance < 40px from burger |
| Win State | When player has collected all 20 burgers |

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Feb 12, 2026 | Claude | Initial PRD creation |

---

**Document Status:** ✅ Ready for Development

**Next Steps:**
1. Review PRD with stakeholders
2. Create technical design document
3. Set up development environment
4. Begin implementation with Claude Code
5. Create test cases based on acceptance criteria

---

*This document should be reviewed and approved before development begins.*
