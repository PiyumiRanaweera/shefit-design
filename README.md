# SheFit — Fitness App Design 💪

> UI/UX design case study · Android Studio · Mobile fitness app for women · 23 screens

A complete mobile app design for **SheFit**, a women's fitness app that builds a
personalized workout plan through an onboarding quiz, then delivers workouts,
video guidance, bookmarks, and activity tracking.

**Status:** design complete · Android (Kotlin) implementation started

![Home screen](screenshots/19-home-screen.png)

---

## The Design

The core idea: **personalization before content.** Instead of dropping users
into a workout library, SheFit runs a friendly guided quiz first — so the very
first workout a user sees already fits her goals, body, and limitations.

### Complete user flow (23 screens)

**1 · First impression** — app icon, splash, and a 3-slide intro carousel
setting expectations before any commitment.

**2 · Personalization quiz** — a step-by-step onboarding with a progress bar,
one question per screen:
motivation → focus areas → height → current weight → target weight →
motivation checkpoint (before/after) → age → **injury screening**

**3 · Account** — sign-up form, profile completion, and social login
(Google / Facebook / Apple / phone).

**4 · The app** — home with featured workouts and levels
(Beginner / Advance / Expert), workout category browser, bookmarks grid,
full-screen video player, and an activity dashboard (calories, steps,
sleep, heart rate).

## Design Decisions (HCI principles applied)

| Decision | Principle |
|---|---|
| Quiz split into single-question screens with a segmented progress bar | Progressive disclosure; visibility of system status |
| Injury/discomfort screening before generating a plan | Safety-aware personalization; error prevention |
| Wheel pickers for height/weight/age instead of free text | Constrained input; prevents invalid data |
| "Before/after" motivation screen placed mid-quiz | Sustaining engagement through a long flow |
| Explanatory helper cards ("This will help us adjust…") | Transparency; users understand why data is asked |
| Card-based single-select answers with icons | Recognition over recall; fast scanning |
| Back arrow on every quiz step | User control and freedom |

## Screens

### Onboarding & Quiz
| | | |
|---|---|---|
| ![Splash](screenshots/02-splash-screen.png) | ![Welcome](screenshots/06-welcome-screen.png) | ![Coach](screenshots/07-coach-intro.png) |
| ![Motivation](screenshots/08-quiz-motivation.png) | ![Focus](screenshots/09-quiz-focus-areas.png) | ![Height](screenshots/10-quiz-height.png) |
| ![Weight](screenshots/11-quiz-current-weight.png) | ![Target](screenshots/12-quiz-target-weight.png) | ![Injury](screenshots/15-quiz-injury-screening.png) |

### Account
| | |
|---|---|
| ![Signup](screenshots/16-signup.png) | ![Social login](screenshots/18-social-login.png) |

### Core App
| | | |
|---|---|---|
| ![Home](screenshots/19-home-screen.png) | ![Levels](screenshots/20-workout-levels.png) | ![Bookmarks](screenshots/21-bookmarks.png) |
| ![Video](screenshots/22-video-player.png) | ![Stats](screenshots/23-activity-stats.png) | |

*(Full set of 23 frames in [`screenshots/`](screenshots/).)*

## Tools

Figma · Design systems · Mobile UX patterns · Android Studio (Kotlin) for implementation
