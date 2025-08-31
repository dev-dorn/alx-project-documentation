# Use Case Diagram - Airbnb Clone Backend

This diagram visualizes the interactions between the system and its key actors.

```mermaid
%% Use Case Diagram
%% Mermaid doesn't officially support UML use case diagrams, but this syntax works for a simple representation

graph TB
    %% Actors
    Guest([Guest])
    Host([Host])
    Admin([Admin])

    %% System
    System((Airbnb Backend))

    %% Use Cases
    Guest -->|Sign Up / Login| System
    Guest -->|Search & Filter Properties| System
    Guest -->|Book Property| System
    Guest -->|Cancel Booking| System
    Guest -->|Leave Review| System
    Guest -->|Add to Wishlist| System

    Host -->|Sign Up / Login| System
    Host -->|Create / Edit Property Listings| System
    Host -->|Manage Bookings| System
    Host -->|Respond to Reviews| System
    Host -->|Receive Payments| System

    Admin -->|Monitor Users| System
    Admin -->|Manage Properties| System
    Admin -->|Manage Bookings & Payments| System
    Admin -->|Send Notifications| System
