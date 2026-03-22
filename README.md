# Adelard-
Menu réseau universitaire 
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define MAX_APPAREILS 10
#define MAX_SALLES 5

// Structure pour un appareil
typedef struct {
    int id;
    char nom[30];
    char ip[16];
    char type[20];
    int estConnecte; // 1 = Connecté, 0 = Déconnecté
    float trafic;    // en Mo
} Appareil;

// Structure pour une salle
typedef struct {
    int idSalle;
    char nomSalle[30];
    Appareil appareils[MAX_APPAREILS];
    int nbAppareils;
} Salle;

// --- PROTOTYPES DES FONCTIONS ---
void ajouterAppareil(Salle *salle);
void afficherSalle(Salle salle);
void rechercherParIP(Salle salles[]);
void changerStatut(Salle salles[]);
void simulerTrafic(Salle salles[]);
void afficherStatistiques(Salle salles[]);
void trierAppareils(Salle *salle);

int main() {
    srand(time(NULL)); // Initialisation pour l'aléatoire
    Salle reseau[MAX_SALLES];
    int choix, numSalle;
    
    // Initialisation par défaut des 5 salles
    for (int i = 0; i < MAX_SALLES; i++) {
        reseau[i].idSalle = i + 1;
        sprintf(reseau[i].nomSalle, "Laboratoire %d", i + 1);
        reseau[i].nbAppareils = 0;
    }

    do {
        printf("\n====================================");
        printf("\n   MENU RESEAU UNIVERSITAIRE");
        printf("\n====================================");
        printf("\n1. Ajouter un appareil");
        printf("\n2. Afficher appareils d'une salle");
        printf("\n3. Rechercher un appareil par IP");
        printf("\n4. Changer le statut d'un appareil");
        printf("\n5. Simuler le trafic reseau");
        printf("\n6. Afficher les statistiques");
        printf("\n7. Trier les appareils");
        printf("\n8. Quitter");
        printf("\nChoix : ");
        scanf("%d", &choix);

        switch (choix) {
            case 1:
                printf("\nChoisir salle (1-5) : ");
                scanf("%d", &numSalle);
                if (numSalle >= 1 && numSalle <= 5)
                    ajouterAppareil(&reseau[numSalle - 1]);
                else
                    printf("Salle invalide !\n");
                break;
            case 2:
                printf("\nChoisir salle (1-5) : ");
                scanf("%d", &numSalle);
                if (numSalle >= 1 && numSalle <= 5)
                    afficherSalle(reseau[numSalle - 1]);
                else
                    printf("Salle invalide !\n");
                break;
            case 3:
                rechercherParIP(reseau);
                break;
            case 4:
                changerStatut(reseau);
                break;
            case 5:
                simulerTrafic(reseau);
                break;
            case 6:
                afficherStatistiques(reseau);
                break;
            case 7:
                printf("\nChoisir salle pour le tri (1-5) : ");
                scanf("%d", &numSalle);
                if (numSalle >= 1 && numSalle <= 5)
                    trierAppareils(&reseau[numSalle - 1]);
                else
                    printf("Salle invalide !\n");
                break;
            case 8:
                printf("Fermeture du programme...\n");
                break;
            default:
                printf("Option invalide !\n");
        }
    } while (choix != 8);

    return 0;
}

// 1. Ajouter un appareil
void ajouterAppareil(Salle *salle) {
    if (salle->nbAppareils >= MAX_APPAREILS) {
        printf("Erreur : Capacite maximale atteinte dans cette salle.\n");
        return;
    }
    Appareil *a = &salle->appareils[salle->nbAppareils];
    printf("Entrer ID : "); scanf("%d", &a->id);
    printf("Nom de l'appareil : "); scanf("%s", a->nom);
    printf("Adresse IP : "); scanf("%s", a->ip);
    printf("Type (PC/Serveur/Routeur) : "); scanf("%s", a->type);
    a->estConnecte = 1; // Par défaut
    a->trafic = 0.0;
    salle->nbAppareils++;
    printf("Appareil ajoute avec succes !\n");
}

// 2. Afficher les appareils
void afficherSalle(Salle salle) {
    if (salle.nbAppareils == 0) {
        printf("\nAucun appareil dans la %s.\n", salle.nomSalle);
        return;
    }
    printf("\n--- Appareils dans %s ---", salle.nomSalle);
    for (int i = 0; i < salle.nbAppareils; i++) {
        printf("\nID: %d | Nom: %s | IP: %s | Type: %s | Statut: %s | Trafic: %.2f Mo",
               salle.appareils[i].id, salle.appareils[i].nom, salle.appareils[i].ip,
               salle.appareils[i].type, (salle.appareils[i].estConnecte ? "ON" : "OFF"),
               salle.appareils[i].trafic);
    }
    printf("\n");
}

// 3. Rechercher par IP
void rechercherParIP(Salle salles[]) {
    char ipCherchee[16];
    printf("Entrer l'IP a rechercher : ");
    scanf("%s", ipCherchee);
    for (int i = 0; i < MAX_SALLES; i++) {
        for (int j = 0; j < salles[i].nbAppareils; j++) {
            if (strcmp(salles[i].appareils[j].ip, ipCherchee) == 0) {
                printf("Trouve dans %s :\n", salles[i].nomSalle);
                printf("Nom: %s, Type: %s, Statut: %s\n", salles[i].appareils[j].nom, 
                       salles[i].appareils[j].type, (salles[i].appareils[j].estConnecte ? "ON" : "OFF"));
                return;
            }
        }
    }
    printf("Appareil non trouve.\n");
}

// 4. Changer statut
void changerStatut(Salle salles[]) {
    char ipCherchee[16];
    printf("Entrer l'IP pour changer le statut : ");
    scanf("%s", ipCherchee);
    for (int i = 0; i < MAX_SALLES; i++) {
        for (int j = 0; j < salles[i].nbAppareils; j++) {
            if (strcmp(salles[i].appareils[j].ip, ipCherchee) == 0) {
                salles[i].appareils[j].estConnecte = !salles[i].appareils[j].estConnecte;
                printf("Statut modifie avec succes (Nouveau statut: %s).\n", 
                       salles[i].appareils[j].estConnecte ? "Connecte" : "Deconnecte");
                return;
            }
        }
    }
    printf("Appareil non trouve.\n");
}

// 5. Simuler Trafic
void simulerTrafic(Salle salles[]) {
    for (int i = 0; i < MAX_SALLES; i++) {
        float traficSalle = 0;
        for (int j = 0; j < salles[i].nbAppareils; j++) {
            if (salles[i].appareils[j].estConnecte) {
                salles[i].appareils[j].trafic += (rand() % 41) + 10; // +10 a 50 Mo
            }
            traficSalle += salles[i].appareils[j].trafic;
        }
        if (traficSalle > 1000) {
            printf("!!! ALERTE SURCHARGE : %s (Total: %.2f Mo) !!!\n", salles[i].nomSalle, traficSalle);
        }
    }
    printf("Simulation terminee.\n");
}

// 6. Statistiques
void afficherStatistiques(Salle salles[]) {
    int totalApp = 0;
    float traficTotalReseau = 0;

    for (int i = 0; i < MAX_SALLES; i++) {
        int connectes = 0;
        float traficSalle = 0;
        Appareil *maxTrafic = &salles[i].appareils[0];

        for (int j = 0; j < salles[i].nbAppareils; j++) {
            if (salles[i].appareils[j].estConnecte) connectes++;
            traficSalle += salles[i].appareils[j].trafic;
            if (salles[i].appareils[j].trafic > maxTrafic->trafic) {
                maxTrafic = &salles[i].appareils[j];
            }
        }
        printf("\n--- Stat %s ---", salles[i].nomSalle);
        printf("\nAppareils: %d (Connectes: %d)", salles[i].nbAppareils, connectes);
        printf("\nTrafic total: %.2f Mo", traficSalle);
        if (salles[i].nbAppareils > 0)
            printf("\nPlus gros trafic: %s (%.2f Mo)", maxTrafic->nom, maxTrafic->trafic);

        totalApp += salles[i].nbAppareils;
        traficTotalReseau += traficSalle;
    }
    printf("\n\nTOTAL RESEAU : Appareils: %d | Trafic: %.2f Mo\n", totalApp, traficTotalReseau);
}

// 7. Trier les appareils (Tri a bulles)
void trierAppareils(Salle *salle) {
    if (salle->nbAppareils < 2) return;
    int critere;
    printf("Trier par : 1. ID | 2. Trafic : ");
    scanf("%d", &critere);

    for (int i = 0; i < salle->nbAppareils - 1; i++) {
        for (int j = 0; j < salle->nbAppareils - i - 1; j++) {
            int condition = (critere == 1) ? 
                (salle->appareils[j].id > salle->appareils[j+1].id) : 
                (salle->appareils[j].trafic < salle->appareils[j+1].trafic);

            if (condition) {
                Appareil temp = salle->appareils[j];
                salle->appareils[j] = salle->appareils[j+1];
                salle->appareils[j+1] = temp;
            }
        }
    }
    printf("Tri effectue.\n");
    afficherSalle(*salle);
}
