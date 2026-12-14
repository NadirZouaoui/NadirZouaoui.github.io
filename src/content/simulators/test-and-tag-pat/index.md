---
draft: false
order: 30
title:
  en: "Test and tag (PAT)"
  fr: "Vérification et étiquetage d'appareils portatifs (PAT)"
summary:
  en: "Bench-top exercise covering in-service inspection and electrical testing of portable appliances to AS/NZS 3760. The trainee runs the tester self-test, inspects ten random appliances, performs earth continuity, insulation and lead tests, tags each item and quarantines faults. Scoring and the register are reported to the LMS."
  fr: "Exercice sur établi couvrant l'inspection en service et les essais électriques d'appareils portatifs selon AS/NZS 3760. Le stagiaire effectue l'autotest du testeur, inspecte dix appareils tirés aléatoirement, réalise les essais de continuité de terre, d'isolement et de cordon, étiquette chaque appareil et met les défauts en quarantaine. La note et le registre sont transmis au LMS."
status: delivered
tech: ["Godot 4", "Blender", "SCORM 1.2", "HTML5"]
cover: "@assets/simulators/test-and-tag-pat/powerboard-lead-test.jpg"
coverAlt:
  en: "Surge-protected power board connected to the portable appliance tester on the inspection bench, showing a 0.12 ohm continuity reading and correct polarity"
  fr: "Multiprise parafoudre raccordée au testeur d'appareils portatifs sur l'établi d'inspection, affichant une continuité de 0,12 ohm et une polarité correcte"
learningGoal:
  en: "Inspect portable electrical equipment and cord assemblies, select and run the required PAT tests for each class, apply pass or out-of-service tags, and quarantine unsafe items to AS/NZS 3760."
  fr: "Inspecter les appareils électriques portatifs et rallonges, choisir et exécuter les essais PAT requis selon la classe, poser les étiquettes conformes ou hors service et mettre en quarantaine les équipements défectueux selon AS/NZS 3760."
heroClip:
  src: /media/simulators/test-and-tag-pat/hero.mp4
  poster: /media/simulators/test-and-tag-pat/hero.jpg
grading:
  pictures:
    - image: "@assets/simulators/test-and-tag-pat/debrief-register.jpg"
      alt:
        en: "End-of-run register marked Satisfactory with 100 % score against an 80 % pass mark, listing all 10 tested items with asset ID, outcome, tag, retest date, tray and action"
        fr: "Registre de fin d'exercice marqué Satisfactory avec une note de 100 % pour un seuil de 80 %, listant les 10 appareils contrôlés avec identifiant, verdict, étiquette, date de recontrôle, bac et action"
      caption:
        en: "End-of-run register: all 10 items with verdict, tag, tray and quarantine action, each row opening its debrief card."
        fr: "Registre de fin d'exercice : les 10 appareils avec verdict, étiquette, bac et action de quarantaine ; chaque ligne ouvre sa fiche de débriefing."
    - image: "@assets/simulators/test-and-tag-pat/debrief-item-card.jpg"
      alt:
        en: "Per-item debrief card for a kettle explaining why the item should have passed, noting a missing 500 V insulation test and an earth clip placed on painted metal"
        fr: "Fiche de débriefing d'une bouilloire expliquant pourquoi l'appareil devait être validé, signalant l'essai d'isolement 500 V omis et la pince de terre posée sur une surface peinte"
      caption:
        en: "Per-item debrief card: true condition, verdict and tag comparison, missed tests and setup mistakes."
        fr: "Fiche de débriefing par appareil : état réel, comparaison du verdict et de l'étiquette, essais omis et erreurs de branchement."
  points:
    - en: "Each run presents 10 items drawn from 9 equipment types (kettle, toaster, desk fan, drill, hair dryer, angle grinder, extension lead, IEC cord and surge-protected power board) with a fresh mix of visual and electrical faults."
      fr: "Chaque session présente 10 appareils issus de 9 types d'équipements (bouilloire, grille-pain, ventilateur, perceuse, sèche-cheveux, meuleuse d'angle, rallonge, cordon CEI et multiprise parafoudre) avec une nouvelle répartition de défauts visuels et électriques."
    - en: "The pass mark is 80 % with no critical error; each item is scored across 13 weighted good-practice criteria."
      fr: "Le seuil de réussite est de 80 % sans erreur critique ; chaque appareil est noté selon 13 critères pondérés de bonnes pratiques."
    - en: "Four critical errors fail the attempt regardless of score: electrically testing an item with visible damage, passing a faulty item, failing to quarantine a faulty item, or passing an item without completing all required tests."
      fr: "Quatre erreurs critiques entraînent l'échec quelle que soit la note : tester électriquement un appareil présentant un défaut visible, valider un appareil défectueux, ne pas mettre en quarantaine un appareil défectueux ou valider un appareil sans avoir exécuté tous ses essais."
    - en: "Failing a good item is treated as the safe error: it costs points rather than triggering an automatic fail."
      fr: "Refuser un appareil sain est traité comme l'erreur sûre : cela retire des points sans entraîner d'échec automatique."
    - en: "Completion status, score out of 100, per-skill entries and a text transcript are sent to the LMS through SCORM 1.2."
      fr: "Le statut, la note sur 100, les entrées par compétence et un relevé texte sont transmis au LMS par SCORM 1.2."
gallery:
  - image: "@assets/simulators/test-and-tag-pat/tester-self-test.jpg"
    alt: { en: "Close-up of the portable appliance tester on the workbench during pre-use self-test, checking the calibration sticker due date", fr: "Gros plan sur le testeur d'appareils portatifs sur l'établi lors de l'autotest préalable, vérifiant la date de validité de l'étiquette d'étalonnage" }
    caption: { en: "Pre-use tester self-test: checking the calibration sticker before running the check box.", fr: "Autotest préalable du testeur : vérification de l'étiquette d'étalonnage avant l'essai sur boîtier de contrôle." }
  - image: "@assets/simulators/test-and-tag-pat/guided-tutorial.jpg"
    alt: { en: "Workbench view with a kettle on the inspection mat, procedure binder, tester, passed tray and red quarantine box, with a guided practice prompt on screen", fr: "Vue de l'établi avec une bouilloire sur le tapis d'inspection, classeur de procédure, testeur, bac conforme et coffre rouge de quarantaine, avec une consigne de prise en main à l'écran" }
    caption: { en: "Guided warm-up on the workbench before the assessed run begins (skippable on resit).", fr: "Prise en main guidée sur l'établi avant l'épreuve notée (possible à passer lors d'une reprise)." }
  - image: "@assets/simulators/test-and-tag-pat/cord-inspection.jpg"
    alt: { en: "Kettle on the mat with a circular magnifier following the power cord to inspect the sheath and anchorage", fr: "Bouilloire sur le tapis avec une loupe circulaire suivant le cordon d'alimentation pour inspecter la gaine et le serre-câble" }
    caption: { en: "Cord run-through with a tracking magnifier to check for cuts, crushing or exposed conductors.", fr: "Inspection du cordon avec loupe de suivi pour détecter coupures, écrasements ou conducteurs dénudés." }
  - image: "@assets/simulators/test-and-tag-pat/fault-cracked-casing.jpg"
    alt: { en: "Close-up inspection of a hair dryer showing a cracked plastic housing", fr: "Inspection rapprochée d'un sèche-cheveux montrant un boîtier plastique fissuré" }
    caption: { en: "Visual fault: cracked enclosure — must be tagged out and quarantined without electrical testing.", fr: "Défaut visuel : boîtier fissuré — à étiqueter hors service et mettre en quarantaine sans essai électrique." }
  - image: "@assets/simulators/test-and-tag-pat/fault-bent-pin.jpg"
    alt: { en: "Close-up inspection of a three-pin Australian plug with a bent active pin", fr: "Inspection rapprochée d'une fiche australienne à trois broches présentant une broche tordue" }
    caption: { en: "Visual fault: bent plug pin spotted during close inspection.", fr: "Défaut visuel : broche de fiche tordue repérée lors de l'inspection rapprochée." }
  - image: "@assets/simulators/test-and-tag-pat/fault-scorched-vent.jpg"
    alt: { en: "Front grille of a hair dryer showing scorching after the removable nozzle has been taken off", fr: "Grille avant d'un sèche-cheveux présentant des traces de brûlure après retrait de l'embout amovible" }
    caption: { en: "Hidden visual fault: scorched air outlet exposed only after removing the nozzle.", fr: "Défaut visuel masqué : sortie d'air brûlée visible uniquement après retrait de l'embout." }
  - image: "@assets/simulators/test-and-tag-pat/pat-earth-test.jpg"
    alt: { en: "Kettle plugged into the PAT with the earth bond clip attached to bare metal, live tester screen overlay and a keypad zoom window highlighting the Start key", fr: "Bouilloire branchée sur le testeur PAT avec pince de terre sur métal nu, écran du testeur en surimpression et loupe sur la touche Démarrer" }
    caption: { en: "Earth continuity test on a Class I appliance with live tester screen and keypad magnifier.", fr: "Essai de continuité de terre sur un appareil de classe I avec écran du testeur et loupe sur le clavier." }
  - image: "@assets/simulators/test-and-tag-pat/powerboard-lead-test.jpg"
    alt: { en: "Four-outlet surge-protected power board undergoing a lead continuity and polarity test reading 0.12 ohm with pass and fail buttons below", fr: "Multiprise parafoudre à quatre prises en cours d'essai de continuité et de polarité affichant 0,12 ohm avec les boutons conforme et défectueux en bas" }
    caption: { en: "Power board lead test: each of the four outlets is tested individually, followed by 250 V insulation.", fr: "Essai de multiprise : chacune des quatre prises est contrôlée individuellement, suivi d'un essai d'isolement à 250 V." }
  - image: "@assets/simulators/test-and-tag-pat/pass-tag-placement.jpg"
    alt: { en: "Attaching a white TESTED PASS tag onto the power cord next to the plug with a 6-month retest date", fr: "Pose d'une étiquette blanche TESTED PASS sur le cordon près de la fiche avec une date de recontrôle à 6 mois" }
    caption: { en: "Placing a Pass tag on the cord with the 6-month workshop retest interval before sorting into trays.", fr: "Pose de l'étiquette de conformité sur le cordon avec l'intervalle atelier de 6 mois avant classement en bac." }
underTheHood:
  - en: "Modelled in Blender and built in Godot 4 with the Compatibility renderer, delivered as both a SCORM 1.2 HTML5 package and a Windows executable."
    fr: "Modélisé dans Blender et réalisé avec Godot 4 et son moteur de rendu Compatibility, livré à la fois en module SCORM 1.2 HTML5 et en exécutable Windows."
  - en: "Readings are computed from a hidden electrical model of each appliance and the trainee's actual setup: clipping onto painted metal reads open, testing with the appliance switched off invalidates insulation resistance, testing a surge-protected power board at 500 V produces a false low reading (250 V required), and running a Class I earth test on a Class II item reads open."
    fr: "Les mesures sont calculées à partir d'un modèle électrique interne de chaque appareil et du branchement réel du stagiaire : une pince posée sur une surface peinte indique un circuit ouvert, un appareil éteint invalide l'essai d'isolement, une multiprise parafoudre testée à 500 V donne un faux défaut (250 V requis) et un essai classe I sur un appareil de classe II indique un circuit ouvert."
  - en: "Removable user parts (kettle jug, hair dryer nozzle) lift off onto the mat and can conceal faults; items cannot be placed in a tray until refitted."
    fr: "Les pièces amovibles sans outil (carafe de bouilloire, embout de sèche-cheveux) se retirent sur le tapis et peuvent masquer des défauts ; l'appareil ne peut être rangé en bac qu'une fois remonté."
  - en: "The simulation never hints or stops the trainee from making a wrong call during the assessed run: every decision is recorded and explained in the end-of-run debrief."
    fr: "La simulation ne donne aucun indice et n'empêche jamais une mauvaise décision pendant l'épreuve : chaque choix est enregistré puis expliqué dans le débriefing final."
  - en: "Automated headless sweeps verify fault coverage, non-duplication and setup edge cases across random seeds prior to delivery."
    fr: "Des batteries de tests automatisés en mode headless vérifient la couverture des défauts, l'absence de doublons et les cas limites de branchement sur de nombreuses graines aléatoires avant livraison."
---

Ten portable appliances and cord assemblies arrive one by one on an inspection workbench. After completing the tester pre-use self-test and an optional guided warm-up, the trainee classifies each item (Class I, Class II, cord set or surge-protected power board), inspects the enclosure, cord and plug, runs the required electrical tests on the simulated PAT when no visual fault is present, applies a Pass or Out of Service tag, and sorts the item into the Passed tray or Quarantine box.

The module was made for an Australian registered training organisation, which uses it to assess UEERL0003 in-service testing and tagging competency to AS/NZS 3760.
