# Money-moving operator changes need a confirm step and a notice rule

- **Rule:** when a spec lets an operator change a value that later gets snapshotted immutably
  (fees, prices), check three things with the product owner before calling it ready: (1) a
  preview + confirmation before commit, because a typo becomes permanent in snapshots;
  (2) whether affected parties need advance notice (e.g. the EU P2B Regulation's 15 days for
  business users when terms change), recorded as an operator process; (3) what remediation is
  allowed for records snapshotted under a mistaken value.
- **Also:** do not let the precision of a money setting (e.g. 2-decimal fee percents) be decided
  as a technical default. It decides whether rounding ever happens, which is a product choice.
- **Why:** the domain-foundation technical review declared "no open questions", but a
  product-owner grilling still changed fee precision, added a confirm step and a notice rule.
