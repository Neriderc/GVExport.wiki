This page contains test scenarios for developers and those testing new versions. The idea is to have a GEDCOM that can be used for testing all different scenarios. As we need new scenarios for testing GVExport, the scenarios should be added here, and the GEDCOM should be updated if current records don't provide the required scenario.

This page is still in development, but the end result should have:
- A table of scenarios and details of the records that fulfill the scenario.
- A GEDCOM that can be loaded into a blank tree in webtrees for use in testing.

# Scenarios

Scenario ID | Description                    | Records fulfilling scenario
------------|--------------------------------|----------------------------
1           | Individual with mother         | Individual XX is the mother of XX
2           | Individual with father         | Individual XX is the father of XX
3           | Individual with brother        | Individual XX is the brother of XX
4           | Individual with sister         | Individual XX is the sister of XX
5           | Male with female spouse        | Individual XX is the wife of XX
6           | Female with male spouse        | Individual XX is the husband of XX
7           | Ex-spouse of spouse            | Individual XX is the husband of XX who has ex-wife XX
6           | Father of ex-spouse of spouse  | Individual XX is the father of XX in scenario 7


# GEDCOM

The GEDCOM has not yet been created.