# Tests earn their place

**Rule:** Keep a test only when it catches a realistic mistake that no other test catches as fast or as clearly.

**Why:** Every test costs run time and upkeep, and near-copies hide which tests matter. Agents add them because each
one looks fine on its own.

**Applies when:** Adding a test beside similar ones, or cleaning up a suite.

**Skip when:** The overlap is at a different level on purpose, such as a fast unit test beside an end-to-end test
that proves the parts connect.

**Smells:**

- Differs from a neighbor only in a value the code doesn't branch on. One value per branch is enough; a rewrite
  that adds branches brings its own tests.
- Repeats a check already made through a caller in another file.

**Test:** Name one small edit to the code, such as a flipped comparison or a dropped condition, that only this test
would catch. If you can't, move any unique check into another test and delete this one.
