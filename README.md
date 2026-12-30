# Linkinbio

Page « link in bio » e-commerce de Claudio Marcelly : https://marcellyclaudio2623.github.io/Linkinbio/

- `index.html` : la page (HTML, CSS et JS dans un seul fichier), publiée par GitHub Pages depuis `main`.
- `og-image.png` : image d'aperçu quand le lien est partagé.
- `outils/historique-google-sheets.gs` : script Google Apps Script qui enregistre la demande d'appel e-commerce (nom, email, WhatsApp, pays, âge et réponses) et le sondage dans Google Sheets, et envoie les contacts dans HubSpot. Il peut aussi recopier les ventes Chariow (clé `CHARIOW_KEY`) et archiver les anciennes demandes (`archiverDemandes`).

Le bouton « Devenir partenaire » ouvre 4 cases (nom, pays, âge, montant à investir) puis WhatsApp avec le message déjà écrit ; rien n'est enregistré dans la feuille.

Les offres et l'affiliation mènent à la boutique Chariow : https://claudiomarcelly.mychariow.co. Les prix affichés sont écrits à la main dans `index.html`, en euros arrondis (la boutique est en ariary, Chariow convertit au taux du moment).
