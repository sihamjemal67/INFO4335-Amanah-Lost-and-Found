
                                                   INFO 4335

SEMESTER 1 2026/2027

SECTION 1

GROUP Assignment

Amanah: An Islamic Campus Lost and Found Mobile Application



GROUP MEMBERS



NAME
MATRIC NUMBER
1
Siham Jemal Hassen
2320670
2
Syazani Rasydan Harits bin Saipol Bahri
2313581
3
Balqis Mohamed Abdiwahab
2227796




1. Introduction
Losing personal belongings is a common problem among university students and staff. Items such as student identification cards, wallets, mobile phones, keys and other personal belongings can easily be misplaced around campus. When this happens, it can be difficult for the owners to find their missing items, especially when there is no central platform to report and search for them.
To address this problem, Amanah is proposed as a mobile application that provides a convenient platform for university students and staff to report lost items and share information about items they have found. Through the application, users can upload pictures, provide item descriptions, browse reported belongings and contact the relevant person to arrange the return of an item.
The application is also inspired by the Islamic value of Amanah, which encourages Muslims to be honest, trustworthy and responsible when handling other people's belongings. By combining technology with Islamic values, Amanah aims to make the process of finding and returning lost belongings easier while encouraging honesty and responsibility within the university community.
2. Objectives
The objectives of the Amanah application are:
To develop a mobile application that allows university students and staff to report lost and found belongings easily.
To provide a platform where users can search, browse and view information about reported items.
To improve communication between individuals who have lost their belongings and those who have found them.
To encourage honesty, trustworthiness and responsibility through the Islamic value of Amanah.
3. Target Users
The Amanah application is mainly designed for members of the university community who may lose or find personal belongings around campus.
Primary Target Users
University Students
Students are the main users of the application. They can report missing belongings, upload pictures of found items, search for reported items and communicate with other users to arrange the return of their belongings.
Secondary Target Users
University Staff and Lecturers
Staff and lecturers can use the application to report items they have found or search for their missing personal belongings.
Campus Administrators
Campus administrators can help monitor reported items, manage inappropriate listings and support the process of returning belongings to their rightful owners.
4. Features and Functionalities
A. User Authentication & Profile Management
Campus-Restricted Registration & Login: Users sign up and log in using their university email address via Firebase Authentication, storing their role (student, staff, or admin), name, and matric/staff ID in the users collection.
Amanah Pledge Onboarding: On first login, users accept a brief reminder based on the Islamic concept of Amanah (trustworthiness and returning luqatah / lost property to its rightful owner).
Profile & Activity History: Users can view and manage their own reported items, active claims, and claim statuses (Pending, Accepted, Rejected, Returned).
B. Lost & Found Item Reporting
Post Lost or Found Item: Users can create a report specifying the listing type (Lost or Found), category (e.g., Matric Card, Wallet, Keys, Electronics, Books), title, description, date, and campus location (e.g., Mahallah, Kulliyyah, Library, Mosque).
Image Upload: Users attach a photo of the item (or a reference photo for lost items), which is uploaded to Firebase Storage with its download URL linked in the items collection.
Privacy-Safe Details (Anti-Fraud): For found items, the finder can optionally withhold specific identifying details (such as the card number or phone wallpaper) to use as verification questions during the claim process.
C. Search, Browse & Filtering
Unified Lost & Found Feed: A scrollable feed displaying reported items with toggle tabs for All, Lost, and Found.
Search & Filter: Users can search items by keyword and filter by Category, Campus Location, Date, and Status (Active, Claimed, Returned).
D. Claiming & Verification Workflow
Submit Claim: When a user spots their missing item, they submit a claim stored in the claims collection with proof of ownership (a text explanation or answering the finder's verification detail).
Accept / Reject Claim: The user who posted the found item reviews incoming claims and chooses to Accept or Reject them.
If Accepted, the item status updates and contact details/coordination instructions are unlocked so both parties can arrange the handover.
If Rejected, the claimant is notified and returned to the item list to continue searching.
Mark as Returned: Once the handover is complete, the finder marks the item as Returned to close the loop.
E. In-App Moderation (Campus Administrators)
Content Monitoring: Admins can review flagged or inappropriate listings and remove spam or policy-violating posts.
Dispute & Return Support: Admins can oversee unresolved claims and help facilitate the return of high-value items (e.g., laptops, wallets, student IDs) through the campus security/lost-and-found office.
5. UI Mock-up

Screen 1: Login & Register Screen
Top Header: App logo (a minimal shield/crescent icon) + Title: Amanah + Tagline: "Honest Hands. Safe Returns."
Form Fields:
University Email input field
Password input field
Primary Action: Full-width Login button (Emerald Green)
Secondary Links: "Forgot Password?" and "New here? Register with Matric/Staff ID"
Footer Note: Short badge reading "Trusted Campus Lost & Found • IIUM Community"

Screen 2: Home Feed (Lost & Found List)
Top App Bar: Greetings ("Assalamu'alaikum, [Name]"), Notification bell icon, and Search bar ("Search keys, matric card, wallet...").
Filter Tabs: Segmented buttons for All | Lost | Found + horizontal scrollable filter chips (Matric Card, Wallet, Keys, Electronics, Library).
Item Cards (List/Grid): Each card shows:
Item thumbnail photo (from Firebase Storage)
Status badge (LOST in amber/red, FOUND in green)
Item title (e.g., "Black Leather Wallet")
Campus location & timestamp (e.g., "Central Library • 2h ago")
Floating Action Button (FAB): Circular + Report button anchored at the bottom right.
Bottom Navigation Bar: Home | My Reports | Claims | Profile

Screen 3: Report Lost / Found Item Screen
Top App Bar: Back arrow + Title: "Report an Item"
Type Selector: Two-option toggle (I Lost Something / I Found Something)
Photo Upload Box: Dashed container with camera icon ("Tap to upload or take a photo")
Input Fields:
Item Title
Category dropdown
Campus Location dropdown
Date & Time picker
Description text area
(Optional for Found items) Verification Note / Secret Detail
Amanah Reminder Checkbox: "I pledge that this information is truthful and given in the spirit of Amanah."
Submit Button: Full-width Submit Report button

Screen 4: Item Details & Claim Screen
Top Media Section: Full-width swipeable photo viewer of the item with a floating back button and status badge (FOUND / LOST).
Details Section:
Item Title, Category, Location, Date Reported
Full Description
Posted By card (User name, role badge e.g. Student, and general contact info once approved)
Action Area (Bottom Sticky Bar):
For Claimants: Claim This Item button (opens a modal/bottom sheet with a "Provide proof of ownership" text box and Submit Claim button).
For Finders: View Incoming Claims (Count) button.

Screen 5: Claim Review & Status Screen
Top App Bar: Back arrow + Title: "Claims Management"
Tabs: Received Claims (as a finder) | My Claims (as a claimant)
Claim Card (Finder View):
Claimant's name & Matric/Staff ID
Item thumbnail & title
Claimant's proof of ownership message
Two action buttons: Accept (solid Emerald Green) and Reject (outlined Red)
Claim Status Banner (Claimant View):
Shows Pending, Accepted (displays handover contact details/button), or Rejected (shows a "Back to Item List" button matching your flowchart).
6. Architecture / Technical Design
Amanah uses a 3-tier serverless mobile architecture powered by Flutter and Firebase, which keeps development fast, scalable, and free from managing a custom backend server.
System Architecture Layers
Layer
Technology / Tool
Responsibility
Presentation Layer (UI)
Flutter + Material Design 3
Renders the cross-platform mobile interface (Android & iOS), forms, item cards, navigation bar, and dialogs.
State Management & Logic
Provider / Riverpod (Flutter State Management)
Manages app state (logged-in user, active filters, form validation, loading states) and mediates between the UI and Firebase services.
Backend & Services Layer
Firebase Authentication
Handles secure sign-up, login, password reset, and user session tokens.
Database Layer
Cloud Firestore (NoSQL)
Stores structured real-time data across the 3 collections (users, items, claims).
Media Storage Layer
Firebase Storage
Stores uploaded item images and returns secure download URLs saved inside each item's document.

Key Technical Flow
Authentication Flow: The Flutter app authenticates the user via Firebase Auth. Once verified, the app fetches the matching role document from Firestore's users collection.
Image Upload & Reporting Flow: When a user submits a report, the image is first uploaded to Firebase Storage (item_images/{itemId}.jpg). The returned download URL is then written together with the item metadata into a new document in Cloud Firestore (items collection).
Real-Time Feed & Search: The Home Feed listens to real-time updates from the items collection using Firestore StreamBuilder, automatically refreshing whenever a new item is posted or its status changes.
Claim Processing: Submitting a claim creates a document in the claims collection referencing both itemId and claimantId. When the finder taps Accept or Reject, the claim's status field is updated in Firestore, immediately reflecting on the claimant's device. If rejected, the UI routes the claimant back to the Home Feed.
Security & Packages (pub.dev)
Security Rules: Firestore Security Rules ensure that only authenticated campus users can read/write items, only the item owner can accept/reject claims on their post, and only admin roles can delete other users' listings.
Core Flutter Packages: firebase_core, firebase_auth, cloud_firestore, firebase_storage, image_picker (for camera/gallery access), and provider (or flutter_riverpod) for state management.
7. Data Model (Firestore)

Amanah keeps its data in Cloud Firestore using 3 collections. Photos are stored in Firebase storage and each item holds the link to its photo.

users - students, staff and admin
items - lost and found item reports
claims - from users stating that an item belongs to them.


Users 
Students, staff and admin
Items
Lost and found item reports
Claims 
From users stating that an item belongs to them.



One user can have many items and many claims. An item can have many claims.






8. Flowchart
The flowchart shows how the user logs in and either reports an item or searches for one and claims it. The person who found the item then either accepts or rejects the claim, and if rejected the user goes back to the item list.

9. References

Flutter Documentation: https://docs.flutter.dev
Firebase Documentation: https://firebase.google.com/docs
Flutter State Management: https://docs.flutter.dev/data-and-backend/state-mgmt/options
Material Design 3: https://m3.material.io
pub.dev (Flutter packages): https://pub.dev
GitHub Markdown Guide: https://docs.github.com/en/get-started/writing-on-github

