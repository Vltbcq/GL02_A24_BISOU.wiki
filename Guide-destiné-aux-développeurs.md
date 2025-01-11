# Introduction

Ce guide s'adresse aux développeurs souhaitant maintenir ou faire évoluer l'application GL02_A24_BISOU. Il détaille l'organisation du code, les conventions adoptées, et propose des pistes d'amélioration.

# Architecture du projet

L'application suit une architecture multicouche inspirée du modèle MVC :

    Dossiers principaux :
        /app : Contient le code source de l'application.
        /test : Contient les tests unitaires.

    Structure interne des couches :
        Model : Définit les classes représentant les données manipulées.
        Controller : Fournit des méthodes pour manipuler les données.
        View : Gère l'affichage des données.
        Security : Contient les classes liées à la sécurité (actuellement limité au logger).