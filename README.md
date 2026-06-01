# dev-19
Rapport – LAB 19 : Architecture MVVM complète avec Room
Compétences visées
Compétence	Rôle
Entity	Définit la structure d’une table SQLite
DAO (Data Access Object)	Interface contenant les requêtes SQL (CRUD)
RoomDatabase	Classe abstraite qui centralise la base et fournit le DAO
Repository	Couche unique d’accès aux données (cache + Room + futur API)
ViewModel	Contient la logique UI, survit aux rotations d’écran
LiveData	Observable lifecycle-aware (mise à jour auto de l’UI)
RecyclerView	Affichage performant d’une liste
Architecture globale du projet
text
[Activity] 
    ↓ observe (LiveData)
[ViewModel] 
    ↓ appelle
[Repository] 
    ↓ interroge
[Room DAO] 
    ↓ lit/écrit
[SQLite Database]
Avantages :

Séparation des responsabilités (MVVM)

Tests facilités

Survie aux changements de configuration (rotation)

Pas de requête bloquante sur le thread principal

Organisation des packages
text
com.example.notesapp/
├── data/
│   ├── entity/          → Note.java
│   ├── dao/             → NoteDao.java
│   └── database/        → NoteDatabase.java
├── repository/          → NoteRepository.java
├── viewmodel/           → NoteViewModel.java
├── adapter/             → NoteAdapter.java
└── ui/                  → MainActivity.java
Rôle détaillé de chaque couche
Couche	Explication
Entity	Annotée @Entity. Correspond à une table SQL. Contient clé primaire, colonnes.
DAO	Interface avec annotations @Insert, @Update, @Delete, @Query. Room génère l’implémentation.
RoomDatabase	Classe abstraite @Database. Fournit une instance singleton pour éviter plusieurs ouvertures de base.
Repository	Décide d’où viennent les données (Room, cache, réseau). Cache les LiveData. Exécute les opérations asynchrones.
ViewModel	Stocke les LiveData observées par l’Activity. Survit aux rotations. N’a pas de référence directe à l’UI.
Adapter	Relie les données (liste de notes) à chaque ligne du RecyclerView.
Flux complet des données
L’utilisateur clique sur « Ajouter » dans MainActivity

L’Activity appelle viewModel.insert(note)

Le ViewModel appelle repository.insert(note)

Le Repository lance un AsyncTask (ou exécuteur) pour appeler dao.insert(note) hors UI Thread

Room écrit dans SQLite

Room notifie automatiquement le LiveData<List<Note>>

L’Activity observe ce LiveData → onChanged() est appelé

L’Activity met à jour l’Adapter avec la nouvelle liste

Le RecyclerView se rafraîchit automatiquement

Pourquoi éviter les requêtes Room sur le thread principal ?
Room interdit par défaut les opérations longues (insert, update, delete, requêtes complexes) sur l’UI Thread car cela peut bloquer l’affichage et provoquer une ANR (Application Not Responding).
Solution : utiliser AsyncTask, Executors, ou Coroutines.

Ce que ViewModel résout concrètement
Problème	Solution ViewModel
Perte des données après rotation d’écran	ViewModel survit à la destruction de l’Activity
Perte après changement de thème (night mode)	Idem
Perte après changement de langue	Idem
Limite : process death (système tue l’app en arrière-plan)	Nécessite SavedStateHandle en complément
Résultat attendu
L’application finale permet :

Fonctionnalité	Description
Champ titre	Saisir le titre de la note
Champ description	Saisir la description
Bouton Ajouter	Insère la note en base
RecyclerView	Affiche toutes les notes (titre + description)
Clic long sur une note	Supprime la note
Persistance	Les notes restent après fermeture / redémarrage de l’app
Tests à réaliser
Test	Résultat attendu
Ajouter une note → rotation écran	La note reste affichée ✅
Ajouter plusieurs notes → quitter l’app → rouvrir	Toutes les notes sont encore là ✅
Supprimer une note → la liste se met à jour	Immédiat ✅
Rotation après suppression → l’état reste cohérent	✅
Acquis du laboratoire
Compétence	Maîtrisée
Différence entre code spaghetti et MVVM	✅
Rôle exact d’une Entity, DAO, RoomDatabase	✅
Rôle du Repository (couche d’abstraction)	✅
Rôle du ViewModel (conservation état + logique UI)	✅
Observer un LiveData depuis une Activity	✅
RecyclerView + Adapter avec données LiveData	✅
Exécution asynchrone (hors UI Thread) pour Room	✅
