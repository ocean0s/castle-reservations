# 🏰 Castle Reservations Manager
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)

A Java Swing app to manage castle reservations, create bookings, track availability, and keep guest information.

# 📌 Features
- Create reservations for dynamically loaded castles.
- Apply discounts on checkout.
- Play a game to earn better discounts.
- Complete 'Help' system

# 🚀 How to Run
## Prerequisites
- JDK 17+

## 1. Clone the repository
```Shell
git clone https://github.com/ocean0s/castle-reservations.git
cd castle-reservations
```

## 2. Run in an IDE
### Eclipse
1. File -> Import… -> Existing Projects into Workspace
2. Select the project root, finish the import.
3. Ensure the project uses the correct JRE System Library (right-click project, then Build Path, then Libraries).
4. Add any JARs in lib/ to the Build Path (if they aren’t already).
5. Run → Run and choose the main class.

### IntelliJ IDEA
1. Open the project folder.
2. IntelliJ will auto-detect the JDK; if not, set Project SDK in Project Structure.
3. Set source folder.
4. Add jhall (right click on the lib, then add).
5. Create a Run/Debug configuration pointing to the main class and run. Or simply open the main file and click on run.

## Data
Files are stored in plain text in the files folder. These save bookings, castles and discounts.
