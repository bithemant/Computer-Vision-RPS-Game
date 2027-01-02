# Computer Vision Rock Paper Scissors

Play Rock Paper Scissors against the computer using hand gestures detected from your webcam — no keyboard input needed during a round.

## What it does

The game opens your webcam, tracks your hand with MediaPipe, and reads your Rock, Paper or Scissors gesture. Press `s` to start a round: a 3-second countdown runs, then you have 1 second to show your move. The computer picks a move at random, the winner is decided, and the score updates on a live dashboard drawn on the video feed.

## Features

- Real-time hand tracking from the webcam (1280×720)
- Handedness-aware gesture recognition — works with your left or right hand
- Gesture classification from MediaPipe hand landmarks (finger and thumb positions)
- 30-frame vote buffer: the move shown most often during the 1-second capture window wins, so a single flickering frame can't decide the round
- 3-second countdown before each round
- Live on-screen dashboard with round number, scores, current moves, last result and who is leading
- Random computer opponent

## How it works

- **Hand tracking:** MediaPipe Hands follows one hand at a time (detection and tracking confidence 0.6) and draws its landmarks on the mirrored video feed.
- **Reading a gesture:** a finger counts as open when its fingertip sits farther from the wrist than its middle joint, so a tilted hand still reads correctly; the thumb is judged by its sideways position, which flips between left and right hands. Rock is a closed fist, Paper is all five digits open, Scissors is index and middle open with the rest closed — any other pose counts as no gesture.
- **A round:** press `s` and a 3-second countdown runs, then a 1-second "Show your move!" window opens. Every frame in that window votes for the gesture it sees, and the most-voted gesture is your move (a 30-frame buffer, about 1 second at 30 FPS). If no gesture was recognised, the round ends with "No valid move" and no point is given.
- **Scoring:** the computer picks its move at random; the win rules, ties and 'No valid move' are covered in [Scoring](#scoring) below. Scores are shown as You vs Hemant on the dashboard card at the right of the video feed, along with the round number, both moves, the last result and who is leading.

## Gestures

Each gesture is recognised from the exact open/closed pattern of your five digits. A finger counts as open when its fingertip sits farther from the wrist than its middle joint (a folded finger curls back closer); the thumb counts as open by its sideways position (which flips between left and right hands).

| Gesture | Thumb | Index | Middle | Ring | Pinky |
| ------- | ----- | ----- | ------ | ---- | ----- |
| Rock | closed | closed | closed | closed | closed |
| Paper | open | open | open | open | open |
| Scissors | closed | open | open | closed | closed |

Any other combination is not a gesture — the frame casts no vote, and if no gesture is recognised during the capture window the round ends with "No valid move". The same applies if MediaPipe reports a handedness other than "Left" or "Right": without knowing which hand it is, the thumb test would be a guess, so that frame casts no vote either. If MediaPipe returns landmarks without any handedness for a frame — or with an empty handedness classification — the landmarks are still drawn but that frame casts no vote, rather than the game crashing.

## Tips for reliable detection

- **A tilted hand is fine for the fingers.** A finger counts as open when its fingertip is farther from the wrist than its middle joint, not by height in the image, so fingers pointing sideways still register. The thumb is still judged sideways (see below), so keep the hand roughly upright for Paper, where the thumb has to stick out to the side.
- **Commit to one gesture for the whole capture window.** Every recognised frame votes and the most-voted gesture wins, so switching gestures halfway through the 1-second window leaves your first gesture with votes that the second one may not outnumber.
- **Spread or fold the thumb deliberately.** The thumb is judged by its sideways position, not by height: tuck it across your palm for Rock and Scissors, and stick it out to the side for Paper.

## Scoring

- **Win rules:** Rock beats Scissors, Scissors beats Paper, Paper beats Rock. The computer picks its move at random.
- **Tie:** both played the same move — no point for either side.
- **No valid move:** if no gesture was recognised during the 1-second capture window, the round ends with "No valid move" and no point is given, but the round number still advances.
- **Running totals:** scores carry across rounds for the whole session. There is no reset key — to start a fresh match, quit with `q` and run the game again.

## Round timeline

One round takes about 4 seconds from the keypress:

| Time | What happens |
| ---- | ------------ |
| `0s` | You press `s`. The previous moves and result clear from the dashboard and the vote buffer empties. |
| `0–3s` | "Get Ready: 3, 2, 1" countdown. Gestures shown now are not counted — get your hand into position. |
| `3–4s` | "Show your move!" capture window. Every frame where a gesture is recognised casts one vote for it. |
| `4s` | The most-voted gesture becomes your move, the computer's move is drawn at random, the winner is decided and the round number advances. |

Two details worth knowing:

- The computer's move is drawn and shown on the dashboard even when your round ends with "No valid move" — it just doesn't score a point for either side.
- Pressing `q` quits at any point, including mid-countdown or mid-capture; the camera is released and the window closes. The unfinished round is not scored. Closing the video window with its ✕ button quits the same way.

## How the vote is counted

During the 1-second capture window, only frames where a gesture is recognised cast a vote — a frame with no hand, or a hand in a pose that is not Rock, Paper or Scissors, adds nothing, so the winner is the most common gesture among recognised frames, not among all frames. Votes go into a buffer that holds the last 30 recognised gestures: on a camera running faster than about 30 FPS, votes from the start of the window roll out of the buffer as newer ones arrive, so the gesture you hold at the end of the window counts for more than one you showed only at the start. If two gestures tie on votes, the one that was recognised first in the buffer wins the round.

## What you see on screen

The video feed is mirrored, so the hand on screen moves the way you expect, with the tracked hand's landmarks and connections drawn over it. Before a round, the top-left of the feed reads "Press 's' to Start Round". Once a round starts it shows a "Get Ready: 3, 2, 1" countdown, then "Show your move!" while the gesture is being read.

The dashboard card on the right of the feed shows:

- **GAME DASHBOARD** — the card title
- **Round** — the current round number
- **You / Hemant** — the running scores
- **Status line** — "You're Leading!", "Hemant is Winning!" or "It's a Tie!", depending on the scores
- **Your Move / Hemant's Move** — the gestures played in the last round
- **Result** — "You Win!", "Hemant Wins!", "Tie" or "No valid move"
- **Controls hint** — "Press 's' to start, 'q' to quit" at the bottom of the card

## Tech stack

- Python
- OpenCV (`cv2`) — webcam capture and on-screen display
- MediaPipe — hand landmark detection and tracking

## How to run

You need Python 3 and a webcam. Install the dependencies first:

```bash
pip install -r requirements.txt
```

Then run the game:

```bash
python stonepapergame.py
```

Controls:

- `s` — start a round (uppercase `S` works too, e.g. with Caps Lock on)
- `q` — quit (uppercase `Q` works too; closing the video window with its ✕ button also quits)

Show your hand clearly to the camera during the "Show your move!" window. Keep your hand steady and well lit for the best detection.

## Configuration

Everything tunable lives in `stonepapergame.py` — there is no separate config file:

- **Camera:** the game reads camera `0` (`cv2.VideoCapture(0)`). Change the `0` to another index if you have more than one camera.
- **Resolution:** `1280×720`, set with `cap.set(cv2.CAP_PROP_FRAME_WIDTH, 1280)` and `cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)`. Lower it if the video lags.
- **Detection confidence:** MediaPipe is created with `min_detection_confidence=0.6` and `min_tracking_confidence=0.6`. Raise them if the hand flickers in and out; lower them if the hand is missed in poor light.
- **Model complexity:** `model_complexity=1` (the full hand model). Set it to `0` for a lighter model on a slower machine.
- **Vote buffer:** `gesture_buffer = deque(maxlen=30)` holds about 1 second of votes at 30 FPS. A larger buffer makes the result steadier against flicker; a smaller one reacts faster but lets a few misread frames count for more.
- **Round timing:** the countdown is 3 seconds and the capture window is 1 second (`3.0 <= elapsed < 4.0` in the round flow). Both live in the round-flow section of the code.

## Troubleshooting

- `No valid move` — hold the gesture steady and fully inside the frame for the whole 1-second "Show your move!" window. A half-seen or moving hand does not register a vote.
- `Could not open camera 0` — the game reads camera `0` (`cv2.VideoCapture(0)`) and exits with this message if the webcam can't be opened, for example because another app is using it, no camera is available, or camera permission was denied. Close other camera apps, check camera permissions, and try again.
- Camera feed drops mid-game — if a frame can't be read (`cap.read()` fails, for example the webcam is unplugged or taken over by another app), the main loop ends and the game exits, printing `Camera feed lost` with reconnect advice in the terminal instead of closing silently. Scores are kept only in memory, so they are lost; reconnect the camera and run the game again to start a fresh match.
- Hand not detected — MediaPipe tracks one hand at a time. Keep a single hand fully in frame, steady and well lit.
- Wrong gesture — the thumb check flips between left and right hands, so either hand works. For Paper, spread all five digits; for Rock, fold them all in; for Scissors, only index and middle out.
- `s`/`q` keys do nothing — the game reads keys with `cv2.waitKey(1)`, so they only register while the "Rock Paper Scissors" window is focused. Click the video window first, then press `s` to start a round or `q` to quit.
- Dashboard looks small — `cap.set` only requests 1280×720, so if your camera actually returns a smaller frame (for example 640×480), the dashboard card and the top-left prompts ("Press 's' to Start Round", the countdown and "Show your move!") scale themselves down to fit that frame instead of being cut off at the bottom or side. At 1280×720 or larger they are drawn at full size (the card at 340×620 px); use a camera mode that gives at least 1280×720 for the full-size card.

## Privacy

Video never leaves your machine. The script only reads frames from the webcam, processes them locally with MediaPipe, and draws the result on screen — it makes no network calls, uploads nothing, and saves no images or video to disk. Scores and moves exist only in memory for the current session and are gone when you quit.

## Known limitations

- **One hand at a time** — MediaPipe is created with `max_num_hands=1`, so a second hand in frame is ignored.
- **Camera 0 only** — there is no camera picker; see Configuration above to point it at another camera.
- **No score reset** — scores run for the whole session; to start a fresh match, quit with `q` and run the game again.
- **A round can't be restarted** — pressing `s` while a round is running does nothing; wait for the round to finish.
- **Webcam required** — the game reads a live camera feed and can't play from a video file.

## Code map

`stonepapergame.py` is a single script, organised top to bottom:

- **MediaPipe setup** — creates the `Hands` tracker (one hand, full model) and the landmark drawing utility.
- **`classify_gesture(landmarks, handed_label)`** — turns one hand's 21 landmarks into `"Rock"`, `"Paper"`, `"Scissors"` or `None`. Finger tests compare each fingertip landmark's (8, 12, 16, 20) distance from the wrist (landmark 0) against its middle joint's (6, 10, 14, 18); the thumb test compares landmarks 4 and 3 sideways, flipping direction for left vs right hands.
- **`decide_winner(user, bot)`** — returns `"Tie"`, `"You Win!"` or `"Hemant Wins!"` from the two moves.
- **Main loop** — reads a frame, mirrors it, converts BGR to RGB for MediaPipe, draws the landmarks, collects gesture votes during the capture window, runs the countdown/capture/scoring flow, draws the dashboard card, then polls the keyboard with `cv2.waitKey(1)` for `s`/`S` and `q`/`Q` and checks the window is still visible, so closing it with the ✕ button quits too.
- **Cleanup** — the main loop runs inside `try`/`finally`, so the camera is released, MediaPipe is closed and the OpenCV windows are destroyed however the game ends: pressing `q`, the camera feed dropping, an error, or Ctrl+C in the terminal.

## Project structure

```
Computer-Vision-RPS-Game/
├── stonepapergame.py                          # The whole game: hand tracking, gesture classification, rounds, dashboard
├── requirements.txt                            # opencv-python, mediapipe
├── Readme.txt                                 # Short overview of the project
└── Stone_Paper_Scissor_Project_Overview_.docx # Project overview document
```
