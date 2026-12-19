# BJT TCAD project

Open BJT_Report.docx for the team report. Parts B, D and E have space for contributions. The cover includes student IDs. Keep this repository private.

## Simulation order

Run DeckBuild from the decks folder so the files share one working directory.

1. Run partA_npn_structure.in to create npn_eq.str. The team base depth is 0.40 µm. For A4, partA_no_buried.in saves its comparison separately.
2. Run partB_gummel.in and partC_output_characteristics.in for Part B. The second filename follows the course naming.
3. Run partC_basewidth.in for the 1 V and 5 V structures. Cut vertically from (0.5, 0) to (0.5, 3) µm. Confirm the width estimates and use out4.log at 0.4 µA/µm to complete C4.
4. Fill the bias, width and resistance placeholders in partD_ce_amplifier.in using Part B. Follow the deck comments for transient runs.
5. For the bonus, run bonus_nmos_structure.in before filling bonus_cs_amplifier.in.

## File status

A and C follow the Victory Device code from the team discussion. B uses the supplied sweeps with Victory commands. D and the bonus are original course templates for ATLAS. This package has not been run in Silvaco. Generated structures and logs are produced locally.
