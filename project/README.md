# RiftStats – Final UX/UI Project

## 1. Problem Statement

League of Legends players can access detailed match statistics, but comparing results and identifying performance patterns often requires manually reviewing multiple matches.

RiftStats aims to make this process clearer through a simplified dashboard, match comparison, and visual performance trends.

## 2. Target Users

- Ranked players who regularly review their performance.
- Casual players who want to understand match statistics without navigating complex interfaces.

## 3. Project Goals

- Provide clear access to player and match statistics.
- Support comparison between exactly two matches from the same game mode.
- Reduce manual calculations with Comparison Insights.
- Visualize short-term KDA patterns through a Performance Trend chart.
- Provide accessible status labels and clear error recovery options.

## 4. Design Process

### Research and Discovery
- Research planning and player interviews.
- User needs, personas, and research insights.
- OP.GG usability and accessibility audit.

### Problem Definition and Wireframes
- Problem statement and How Might We questions.
- User journeys and decision flows.
- Low-fidelity mobile wireframes.
- Error states and match-selection states.

### High-Fidelity Design and Prototype
- Dark-mode visual design system.
- Mobile screens (393 × 852).
- Desktop comparison screen (1440 × 1024).
- Interactive Figma navigation and selection states.

## 5. Main User Flow

1. Enter a Riot ID.
2. Review the player dashboard.
3. Open match history.
4. View an individual match or select two matches.
5. Compare match statistics and calculated differences.
6. Return to match history or the dashboard.

## 6. Design Refinements

### Comparison Insights

The comparison screen displays calculated differences in Damage, Gold, and CS, reducing the need to calculate differences manually.

### Performance Trend

The dashboard displays KDA Ratio across five illustrative Ranked matches to help users observe short-term patterns.

These values do not independently establish long-term player improvement.

## 7. Usability Testing

Usability testing was documented in FigJam Section 24.

Feedback identified a missing navigation option from Match History to the Dashboard. A Back to Dashboard action was added, and the updated navigation was checked.

## 8. Limitations

- This is a Figma prototype, not a fully implemented application.
- Player searches and match data are simulated.
- The same-game-mode comparison rule is demonstrated through predefined states rather than dynamic validation.
- The Performance Trend uses illustrative sample data.
- The prototype does not connect to the Riot Games API.

## 9. Project Resources

- [Figma Design and Prototype](https://www.figma.com/design/AU1QNeOHtxHY2QD6WdacKp/RiftStats-%E2%80%93-UX-UI-Design-Project)
- [FigJam Research Board](https://www.figma.com/board/4BlOYrkJKLcZ1wYGGfdBvg/RiftStats---User-Research)
