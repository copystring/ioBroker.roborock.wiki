Diese Liste soll neuen Nutzern Hilfestellung bei der Verwendung des Adapters geben.

Ergänzungen und Korrekturen der Liste sind willkommen!

# cleaningInfo.*

* **clean_area** - Total Area
    | Wert | Bedeutung |
    | :---: | :--- |
    | n | Summe der gereinigten Fläche in m²|

* **clean_count** - Cycles
    | Wert | Bedeutung |
    | :---: | :--- |
    | n | Gesamtzahl der Reinigungszyklen |

* **clean_time** - Total Time
    | Wert | Bedeutung |
    | :---: | :--- |
    | n | Dauer insgesamt in Stunden |

* **dust_collection_count** - Times Dust Collected
    >Dock  
    >Anzahl der Entleerungen des Staubbehälters im Dock

    | Wert | Bedeutung |
    | :---: | :---: |
    | n | Anzahl |

# cleaninginfo.Records.n

* **cleaninginfo.Records.n**
    | Wert | Bedeutung |
    | :---: | :---: |
    | n | Nummer des Reinigungsvorganges |

* **area** - Cleaning Area
    | Wert | Bedeutung |
    | :---: | :---: |
    | n | gereinigte Fläche in m² |

* **begin** - Start cleaning time
    | Wert | Bedeutung |
    | :---: | :---: |
    | ... | Start (Tag, Uhrzeit) |

* **clean_type** - Clean Type
    | Wert | Bedeutung |
    | :---: | :---: |
    | 1 | Gesamtreinigung (alle Räume) |
    | 2 | Zonenreinigung |
    | 3 | Raumreinigung |

* **complete** - Completion Type
    > Ende Art

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | abgebrochen |
    | 1 | normal beendet |

* **duration** - Duration cleaning time
    | Wert | Bedeutung |
    | :---: | :---: |
    | n | Reinigungsdauer in Minuten |

* **dust_collection_status** - Dust Collection Status
    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | gesaugt |
    | 1 | gesaugt + gewischt |

* **end** - End cleaning time
    | Wert | Bedeutung |
    | :---: | :---: |
    | ... | Ende (Tag, Uhrzeit) |

* **finish_reason** - Clean Finish Reason
    | Wert | Bedeutung |
    | :---: | :---: |
    | 21 | ? |
    | 24 | ? |
    | 52 | ? |
    | 54 | ? |
    | 56 | ? |

* **map_flag** - ID of used map
    | Wert | Bedeutung |
    | :---: | :---: |
    | n | Nummer der genutzten Karte, z.B. Etage |

* **start_type** - Start Type
    | Wert | Bedeutung |
    | :---: | :---: |
    | 1 | manuell (Knopfdruck am Roboter) |
    | 2 | via App (aus App oder ioBroker) |
    | 3 | Planstart (durch Zeitplanung in der App) |
    | 101 | ? |

* **wash_count** - Number of washes
    > Dock

    | Wert | Bedeutung |
    | :---: | :---: |
    | n | Anzahl (der Reinigungen in der Waschstation?) |

# commands.*

* **app_charge** - Charge vacuum
    >Laden beginnen
  
    | Wert | Bedeutung |
    | :---: | :---: |
    | true | Andocken an Ladestation, Laden beginnt |

* **app_pause** - Pause vacuum
    > Unterbrechnung /  Pause

    | Wert | Bedeutung |
    | :---: | :---: |
    | true | Pause beginnt |

* **app_segment_clean** - Start room cleaning
    > Einzelzimmerreinigung

    | Wert | Bedeutung |
    | :---: | :---: |
    | true | Start Einzelzimmerreinigung |

* **find_me** - Find me
    > Suche nach dem Roboter

    | Wert | Bedeutung |
    | :---: | :---: |
    | true | suchen, Roboter meldet sich vom aktuellen Standort |

* **resume_segment_clean** - Resume room cleaning
    > Einzelzimmerreinigung fortsetzen

    | Wert | Bedeutung |
    | :---: | :---: |
    | true | Fortsetzen der Einzelzimmerreinigung |

* **resume_zoned_clean** - Resume zone cleaning
    > Zonenreinigung fortsetzen

    | Wert | Bedeutung |
    | :---: | :---: |
    | true | Fortsetzen der Zonenreinigung |

* **set_carpet_clean_mode** - Carpet Avoidance Mode
    > Teppichvermeidungsmodus

    | Wert | Bedeutung |
    | :---: | :---: |
    | Avoid | vermeiden Teppich |
    | Rise | anheben Wischmopp |
    | Ignore | ignorieren Teppich |

* **set_custom_mode** - Sunction power
    > Saugstärke

    | Wert | Bedeutung |
    | :---: | :---: |
    | 101 | leise |
    | 102 | normal / balanced |
    | 103 | turbo |
    | 104 | max |
    | 105 | aus / off |
    | 108 | max+ |

* **set_mop_mode** - Mop Route
    > Wischroute

    | Wert | Bedeutung |
    | :---: | :---: |
    | 300 | normal |
    | 301 | gründlich |
    | 303 | gründlich+ |

* **set_water_box_custom_mode** - Scrub intensity
    > Wischintensität

    | Wert | Bedeutung |
    | :---: | :---: |
    | 200 | aus |
    | 201 | normal |
    | 202 | mittel |
    | 203 | intensiv |

# consumables.*

* **125** - Main brush life
    > Hauptbürste

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 … 100 % | Zustand der Hauptbürste (Nutzungsdauer, ok = 100%) |

* **126** - Side brush life
    > seitliche Bürste

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 … 100 % | Zustand der seitlichen Bürste  (Nutzungsdauer, ok = 100%) |

* **127** - Filter life
    > Filter

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 … 100 % | Zustand des Staubfilters (Nutzungsdauer, ok = 100%) |

* **cleaning_brush_work_times** - High-speed maintenance brush
    > Dock  
    > Wasserfilter Anzahl Benutzung

    | Wert | Bedeutung |
    | :---: | :---: |
    | n | Anzahl Benutzung |

* **sensor_dirty_time** - Sensors time since last cleaning
    > Zustand der Sensoren

    | Wert | Bedeutung |
    | :---: | :---: |
    | n | Zeit seit der letzten Reinigung in Stunden |

* **strainer_work_times** - Water Filter
    > Dock  
    > Reinigungsbürste Anzahl Benutzung

    | Wert | Bedeutung |
    | :---: | :---: |
    | n | Anzahl Benutzung |

# deviceStatus.*

* **back_type** - Back Type
    > Dock  
    > Wie der roborock in die Reinigungsstation fährt

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | Vorwärts -> Laden und Staubbehälter entleeren |
    | 1 | Rückwärts -> Mopp Waschen |

* **back_type** - Back Type
    > Rückkehrart

    | Wert | Bedeutung |
    | :---: | :---: |
    | -1 | nein (ist nicht beim Rückkehren) |
    | 0 | fährt zurück |

* **battery** - Battery Percentage
    > Ladezustand des Akkus

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 … 100 % | Akkuladezustand |

* **carpet_clean_mode** - Carpet Avoidance Mode
    > Teppichvermeidungsmodus

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | vermeiden Teppich / avoid |
    | 1 | anheben Wischmopp / rise |
    | 2 | ignorieren Teppich / ignore |

* **clean_percent** - Cleaning progress
    > Reinigungsfortschritt

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 … 100 %  | Reinigungsfortschritt |

* **dock_error_status** - Dock Error Status
    > Dock  
    > Fehlernummer

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | kein Fehler |
    | 38 | Wassertank leer |
    | 39 | Schmutzwasserbehälter voll |
    | 40 | Wasserfilter fehlt |

* **dock_type** - Dock Type
    > Dock  
    > Typ

    | Wert | Codename | Saugroboter |
    | :---: | :---: | :---: |
    | 0 | - | Ladestation
    | 1 | Onyx | S7+/S7Plus (Absaugstation)
    | 2 | Onyx2 | G10
    | 3 | Onyx3 | S7 Pro, MaxV Ultra
    | 5 | Onyx-C | S8, S8 Plus, Q8, Q8 Max
    | 6 | Onyx3 Plus | S7 Max Ultra
    | 7 | Onyx4 | S8 Pro Ultra
    | 8 | PEARL | Q Revo, P10
    | 9 | Codename noch nicht bekannt | Q Revo Pro

* **fan_power** - Fan power
    > Saugstärke

    | Wert | Bedeutung |
    | :---: | :---: |
    | 101 | leise |
    | 102 | normal / balanced |
    | 103 | turbo |
    | 104 | max |
    | 105 | aus / off |
    | 108 | max+ |

* **home_sec_status** - Home Security Status
    > Sicherheitsstatus (?)

    | Wert | Bedeutung |
    | :---:  | :---: |
    | 0 | ? |
    | 101 | bei Kamera eingeschaltet |
    | 102 | bei Kamera ausgeschaltet |

* **in_cleaning** - is Cleaning
    > Reinigungsart

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | nein |
    | 2 | Zone |
    | 3 | Raum |

* **in_fresh_state** - in Fresh State
    > ?

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | ? |
    | 1 | ? |

* **in_returning** - is returning
    > auf Rückkehr

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | nein |
    | 1 | ja |

* **is_exploring** - is Exploring
    > Räume erkunden, Karte erstellen

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | nein |
    | 1 | ja |

* **is_locating** - is Locating
    > Positionsbestimmung

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | nein |
    | 1 | ja |

* **lab_status** - Lab Status
    > ?

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | ? |
    | 1 | ? |

* **mop_mode** - Mop mode
    > Wischroute

    | Wert | Bedeutung |
    | :---: | :---: |
    | 300 | normal |
    | 301 | gründlich |
    | 303 | gründlich+ |

* **state** - State
    > Status

    | Wert | Bedeutung |
    | :---: | :---: |
    | 1 | unbekannt |
    | 2 | schlafend, ohne laden |
    | 3 | inaktiv / idle |
    | 5 | reinigt |
    | 6 | Fahrt zur Ladestation |
    | 7 | Fernsteuerung |
    | 8 | laden |
    | 10 | Pause |
    | 11 | Punktreinigung |
    | 12 | Fehler |
    | 16 | Fahrt zum Ziel |
    | 17 | Zonenreinigung |
    | 18 | Raumreinigung |
    | 22 | Staubbehälter leeren (im Dock) |
    | 23 | Mopp waschen (im Dock) |
    | 26 | fahre Mopp waschen (im Dock) |
    | 29 | Karte erstellen |

* **wash_phase** - Wash Phase
    > Dock  
    > Waschphase

    | Wert | Bedeutung |
    | :---: | :---: |
    | 10 | Befüllen Roboter Wassertank |
    | 11 | Mopp Waschen mit Wasser und Reinigungsbürste |
    | 12 | Wasserauffang der Station unter Reinigungsbürste leeren |
    | 13 | Mopp Waschen nur Reinigungsbürste (Auswringen) |
    | 14 | Reinigungsbürste in Parkposition fahren |
  
* **wash_ready** - Wash Ready
    > Dock  
    > Waschen Zustand

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | steht in Ladeposition im Dock, nicht bereit zum Mopp Waschen |
    | 1 | steht in Waschposition im Dock und ggf. Wasser nachtanken |

* **water_box_carriage_status** - Water Box Carriage Status
    > Wischmopp

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | entfernt |
    | 1 | installiert |

* **water_box_custom_mode** - Scrub Intensity
    > ?

    | Wert | Bedeutung |
    | :---: | :---: |
    | ? | ? |
  
* **water_box_mod** - Amount of water to use
    > Wischintensität

    | Wert | Bedeutung |
    | :---:  | :---: |
    | 200 | aus |
    | 201 | normal |
    | 202 | mittel |
    | 203 | intensiv |

* **water_box_status** - Water Box Status
    > Wassertank

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | entfernt |
    | 1 | installiert |

* **water_shortage_status** - Water Shortage Status
    > Wasserstand (Wovon? Keine Abhängigkeit vom Füllstand des Robotertankes festzustellen.)

    | Wert | Bedeutung |
    | :---: | :---: |
    | 0 | ? |
    | 1 | ? |

# floors.*

* **cleanCount** - Clean count
    > Reinigungszyklen, Anzahl  
    > (Es sind nur diese drei Werte möglich.)

    | Wert | Bedeutung |
    | :---: | :---: |
    | 1 | ein Durchgang |
    | 2 | zwei Durchgänge |
    | 3 | drei Durchgänge |

* **n.xx** - Etagen- und Raumname
    > Etagen- und Raumname aus der Handy-App
  
    | Wert | Bedeutung |
    | :---: | :---: |
    | n | Etagennummer - Etagenname|
    | xx | Raumnummer - Raumname|
