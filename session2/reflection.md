# Reflection

# Q1: How do Issues and pull requests together support change control?

Issues record the requested change, its purpose, and what needs to be done. A pull request links the work to the issue and allows team members to review the changes before merging. This creates a clear record of the change from the initial request until completion.

# Q2: Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The conflict happened because two branches changed the same line in `session2/conflict-demo.md` differently. Git could not decide automatically which version to keep. A team can reduce conflicts by communicating with each other, dividing tasks clearly, pulling the latest changes regularly, and merging smaller changes more often.

# Q3: What would be lost if people merged straight into main without a pull request?

The team would lose the opportunity to review changes before they are added to the main branch. There would also be less discussion, feedback, and documentation about why the changes were made. Mistakes might go unnoticed and become harder to track or fix later.