# Description

<!-- 
Veuillez fournir une description détaillée de vos changements.
Incluez le contexte et les raisons pour lesquelles ce changement est nécessaire.
-->

## Type de changement

<!-- Veuillez supprimer les options qui ne sont pas pertinentes. -->

- [ ] ✨ Nouvelle fonctionnalité (changement non rétrocompatible)
- [ ] 🐛 Correction de bug (changement non rétrocompatible)
- [ ] 📚 Documentation (changement de documentation)
- [ ] ♻️ Refactoring (aucune fonctionnalité impactée)
- [ ] 🧪 Tests (ajout ou correction de tests)
- [ ] 🚀 Performance (amélioration de performance)
- [ ] 🎨 Style (changements qui n'affectent pas la signification du code)
- [ ] 🔧 Configuration (changements de configuration)
- [ ] ⚡ Build (changements dans le système de build)
- [ ] 📦 Dépendances (mise à jour de dépendances)
- [ ] 🔒 Sécurité (améliorations de sécurité)

## Checklist

### Pour les développeurs
- [ ] Mon code suit les conventions de style du projet
- [ ] J'ai effectué une auto-révision de mon propre code
- [ ] J'ai commenté mon code, en particulier dans les parties complexes
- [ ] J'ai effectué les changements correspondants dans la documentation
- [ ] Mes changements ne génèrent pas de nouveaux avertissements
- [ ] J'ai ajouté des tests qui prouvent que ma correction est efficace
- [ ] Les tests unitaires passent localement avec mes changements
- [ ] Les tests d'intégration passent localement avec mes changements
- [ ] Les tests E2E passent localement avec mes changements

### Pour les revueurs
- [ ] La PR a un titre clair et descriptif
- [ ] La PR a une description détaillée des changements
- [ ] La PR est liée à une issue (si applicable)
- [ ] Le code a été testé localement
- [ ] Les tests automatisés couvrent les changements
- [ ] La documentation a été mise à jour si nécessaire
- [ ] Les changements respectent les bonnes pratiques de sécurité

## Tests effectués

<!-- 
Décrivez les tests que vous avez effectués pour vérifier vos changements.
Fournissez des instructions pour que les revueurs puissent reproduire les tests.
-->

### Backend
- [ ] Tests unitaires
- [ ] Tests d'intégration
- [ ] Tests de performance
- [ ] Tests de sécurité

### Frontend
- [ ] Tests unitaires
- [ ] Tests de composants
- [ ] Tests E2E
- [ ] Tests d'accessibilité

## Captures d'écran

<!-- 
Si vos changements incluent des modifications d'interface utilisateur,
veuillez ajouter des captures d'écran avant/après.
-->

**Avant:**
<!-- Ajouter capture d'écran avant les changements -->

**Après:**
<!-- Ajouter capture d'écran après les changements -->

## Notes supplémentaires

<!-- 
Ajoutez toute information supplémentaire qui pourrait être utile aux revueurs.
Par exemple:
- Problèmes connus
- Dépendances critiques
- Instructions de déploiement spéciales
- Migrations de base de données nécessaires
-->

## Liens pertinents

- Issue liée: <!-- ex: #123 -->
- Documentation: <!-- lien vers documentation -->
- Plan de test: <!-- lien vers plan de test -->

## Checklist de sécurité

- [ ] Les données sensibles sont chiffrées
- [ ] Les validations d'entrée sont implémentées
- [ ] Les autorisations sont vérifiées
- [ ] Les tokens sont gérés correctement
- [ ] Aucune information sensible dans les logs
- [ ] Les CORS sont configurés correctement
- [ ] Les en-têtes de sécurité sont présents

## Impact sur les performances

<!-- 
Décrivez l'impact de vos changements sur les performances.
Incluez des métriques si disponibles.
-->

- Temps de chargement: 
- Utilisation mémoire: 
- Temps de réponse API: 

## Migration de données

<!-- 
Si vos changements nécessitent une migration de données,
décrivez les étapes nécessaires.
-->

```sql
-- Exemple de migration SQL
ALTER TABLE payments ADD COLUMN IF NOT EXISTS metadata JSONB DEFAULT '{}';
