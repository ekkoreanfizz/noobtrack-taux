# noobtrack-taux

Taux et barèmes officiels utilisés par l'application **Noobtrack** (suivi de patrimoine en stockage local).

- `taux.json` : barème de l'impôt sur le revenu, prélèvements sociaux, plafonds PER (selon le PASS), dons, assurance vie, PEA, taux des livrets réglementés. Chaque bloc indique sa source et sa prochaine révision.
- `ttf-2026.json` : sociétés soumises à la taxe sur les transactions financières (0,4 %) en 2026.

L'application lit ces fichiers à l'ouverture et propose les changements à l'utilisateur, qui décide de les appliquer.
Ce dépôt ne contient aucune donnée personnelle.

Vérifié le 9 décembre 2026.
