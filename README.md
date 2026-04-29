# Playlist-Manager-Cpp
#include <iostream>
#include <string>
using namespace std;

class Song {
public:
    string title;
    Song* next;
    Song* prev;

    Song(string t) {
        title = t;
        next = prev = NULL;
    }
};

class Playlist {
private:
    Song* head;
    Song* current;

public:
    Playlist() {
        head = NULL;
        current = NULL;
    }

    void addSong(string title) {
        Song* newSong = new Song(title);

        if (head == NULL) {
            head = current = newSong;
            cout << "Song added as first song\n";
            return;
        }

        Song* temp = head;
        while (temp->next != NULL)
            temp = temp->next;

        temp->next = newSong;
        newSong->prev = temp;

        cout << "Song added\n";
    }

    void deleteSong(string title) {
        if (!head) {
            cout << "Playlist empty\n";
            return;
        }

        Song* temp = head;
        while (temp && temp->title != title)
            temp = temp->next;

        if (!temp) {
            cout << "Song not found\n";
            return;
        }

        if (temp == head) {
            head = head->next;
            if (head) head->prev = NULL;
        } else {
            if (temp->prev) temp->prev->next = temp->next;
            if (temp->next) temp->next->prev = temp->prev;
        }

        if (current == temp)
            current = head;

        delete temp;
        cout << "Song deleted\n";
    }

    void playCurrent() {
        if (!current) {
            cout << "No song playing\n";
            return;
        }
        cout << "Now Playing: " << current->title << endl;
    }

    void playNext() {
        if (current && current->next) {
            current = current->next;
            playCurrent();
        } else {
            cout << "Last song reached\n";
        }
    }

    void playPrev() {
        if (current && current->prev) {
            current = current->prev;
            playCurrent();
        } else {
            cout << "First song reached\n";
        }
    }

    void showPlaylist() {
        if (!head) {
            cout << "Playlist empty\n";
            return;
        }

        Song* temp = head;
        cout << "\nPlaylist:\n";
        while (temp) {
            cout << temp->title << " -> ";
            temp = temp->next;
        }
        cout << "NULL\n";
    }
};

int main() {
    Playlist p;
    int choice;
    string title;

    do {
        cout << "\n1.Add Song\n2.Delete Song\n3.Play Current\n4.Next\n5.Previous\n6.Show Playlist\n0.Exit\n";
        cout << "Enter choice: ";
        cin >> choice;
        cin.ignore();

        switch (choice) {
        case 1:
            cout << "Enter song title: ";
            getline(cin, title);
            p.addSong(title);
            break;

        case 2:
            cout << "Enter song title to delete: ";
            getline(cin, title);
            p.deleteSong(title);
            break;

        case 3:
            p.playCurrent();
            break;

        case 4:
            p.playNext();
            break;

        case 5:
            p.playPrev();
            break;

        case 6:
            p.showPlaylist();
            break;

        case 0:
            cout << "Exiting...\n";
            break;

        default:
            cout << "Invalid choice\n";
        }

    } while (choice != 0);

    return 0;
}
