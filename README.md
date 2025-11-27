# Borne de recharge AC 230 V pour véhicule électrique (mode 3 – ISO 61851)

Projet de 4ᵉ année de cycle ingénieur (Polytech Paris-Saclay) : conception d’une
**borne de recharge AC 230 V monophasée en mode 3** conforme à la norme **ISO 61851**,
avec contrôle de la charge par signal **CP (Control Pilot)**.

Ce dépôt est centré sur la **carte électronique de contrôle** (carte sans
électronique de puissance) que j’ai conçu, routé et testé avec mon binome, en interaction avec un
simulateur de véhicule **Schneider EVA1SADS**.

---

## 🎯 Objectifs du projet

- Comprendre l’architecture d’une borne de recharge AC en **mode 3** (ISO 61851).
- Concevoir la **carte de contrôle** gérant le dialogue avec le véhicule via le signal CP :
  - génération des niveaux de tension exigés par la norme,
  - détection des états véhicule (connecté, prêt à charger, ventilation, défaut, etc.),
  - adaptation en tension et protection de la ligne de commande.
- Vérifier la conformité fonctionnelle de la carte à l’aide d’un
  **simulateur de véhicule** et d’instrumentation (alimentation de labo, oscilloscope).

> ⚠️ Ce projet ne couvre pas la partie **électronique de puissance** (contacteurs, mesure de courant, protections haute puissance) :
> le focus est sur la **carte de commande / interface CP**.

---

## 🧱 Architecture globale

### Principe général (mode 3 – ISO 61851)

En mode 3, la borne :

- fournit l’énergie en AC 230 V,
- communique avec le véhicule via un **signal PWM sur la ligne CP**, codant :
  - la présence du véhicule,
  - l’autorisation de charge,
  - le courant maximal disponible,
  - certains états de défaut / ventilation.

La carte de contrôle joue le rôle d’**interface intelligente** entre :

- l’utilisateur / la logique de pilotage,
- le véhicule (via CP),
- la partie puissance (contacteurs) – abstraite dans ce projet.

### Rôle de la carte de contrôle

La carte conçue :

- génère le signal CP avec les **niveaux de tension** et la **résistance de pull-down** appropriés,
- mesure / conditionne le retour CP (présence de diodes, états véhicule),
- permet la **sélection du courant maximal de charge** via des réseaux résistifs.

---

## 🔌 Composants clés de la carte

- **Génération du signal CP** :
  - diviseur résistif conforme à la norme ISO 61851,
  - possibilité de moduler le duty cycle pour coder le courant max.
- **Circuit de commande du contacteur** :
  - diode de roue libre,
  - transistor CMOS - IRLD120,
  - bornier vers l'électronique de puissance.
- **Interface système** :
  - headers pour connecter le microcontrôleur (ESP32),
  - bornier d’alimentation basse tension de la carte.

---

## 🧪 Ce que j’ai réalisé dans ce projet

- **Étude normative & bibliographique** :
  - lecture de la norme ISO 61851 (mode 3),
  - compréhension détaillée des **niveaux de tension CP**, des résistances de détection et de la codification du courant.

- **Dimensionnement et choix des composants** :
  - calculs des réseaux de résistances pour respecter les niveaux de tension CP (états A, B, C),
  - choix des composants passifs (résistances, condensateurs) et de l’interface analogique,
  - prise en compte des **contraintes de tolérance** et de robustesse (plages de tension, perturbations possibles).

- **Prototypage sur plaque à essai (breadboard)** :
  - réalisation du **montage CP** sur plaque d’essai,
  - tests avec alimentation de laboratoire, multimètre et oscilloscope,
  - vérification :
    - des niveaux de tension sur la ligne CP,
    - des transitions d’états en fonction des conditions simulées.

- **Conception de la carte électronique sous Altium Designer** :
  - saisie du schéma (netlist complète de la carte de contrôle),
  - placement des composants en prenant en compte :
    - la séparation logique / puissance,
    - la robustesse mécanique (connecteurs, borniers),
  - **routage de la carte** :
    - gestion des retours de masse,
    - largeurs de pistes adaptées,
    - lisibilité et maintenabilité du layout.

- **Tests de la carte fabriquée** :
  - validation de la carte une fois les PCB reçus et soudés,
  - connexion au **simulateur de véhicule Schneider EVA1SADS**,
  - vérification :
    - des transitions d’états CP (tension / forme de signal),
    - du comportement dans les cas principaux (véhicule connecté / prêt à charger / défaut),
    - cohérence avec les mesures précédemment réalisées sur plaque d’essai.

---

## 🛠 Outils & environnement

- **Altium Designer** pour la saisie de schéma et le routage PCB,
- **Oscilloscope** + alimentation de laboratoire pour les tests,
- **Simulateur de véhicule Schneider EVA1SADS** pour la validation fonctionnelle,
- Documents normatifs (**ISO 61851**) et datasheets des composants.

---

## 📂 Organisation du dépôt (suggestion)

```text
APP4_Borne_de recharge_pour_VE_N°_4_Version1.0/   # Fichiers schéma Altium (SchDoc, PrjPcb, PcbDoc, Gerbers, etc) ET exports PDF
vidéo de demo                                 
