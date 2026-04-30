# -------- Mood Map -------- 

MOODS = { 

"1": "Happy", 

"2": "Excited", 

"3": "Neutral", 

"4": "Angry", 

"5": "Sad", 

"6": "Content" 

} 

 

# -------- Register UserData -------- 

class RegisterUserData: 

def __init__(self): 

self.users = {} 

 

def storeUsername(self, id: str, pwd: str) -> bool: 

if id in self.users: 

return False 

self.users[id] = pwd 

return True 

 

 

# -------- Register Processor -------- 

class RegisterProcessor: 

def verify(self, id: str, pwd: str) -> bool: 

return len(id) > 0 and len(pwd) > 0 

 

def match(self, pwd: str, pwd2: str) -> bool: 

return pwd == pwd2 

 

 

# -------- Register Manager -------- 

class Register: 

def __init__(self, data): 

self.processor = RegisterProcessor() 

self.data = data 

 

def createUser(self): 

username = input("Enter username: ") 

pwd = input("Enter password: ") 

pwd2 = input("Confirm password: ") 

 

if not self.processor.verify(username, pwd): 

print("Invalid input.") 

return 

 

if not self.processor.match(pwd, pwd2): 

print("Passwords do not match.") 

return 

 

if self.data.storeUsername(username, pwd): 

print("Account successfully created!") 

else: 

print("User already exists.") 

 

 

# -------- Login UserData -------- 

class LoginUserData: 

def __init__(self, shared_users): 

self.users = shared_users 

 

def hasUser(self, id: str, pwd: str) -> bool: 

return self.users.get(id) == pwd 

 

 

# -------- Login Processor -------- 

class LoginProcessor: 

def validate(self, id: str, pwd: str) -> bool: 

return len(id) > 0 and len(pwd) > 0 

 

 

# -------- Login Manager -------- 

class Login: 

def __init__(self, data): 

self.processor = LoginProcessor() 

self.data = data 

 

def login(self): 

username = input("Enter username: ") 

pwd = input("Enter password: ") 

 

if not self.processor.validate(username, pwd): 

print("Invalid credentials.") 

return False 

 

result = self.data.hasUser(username, pwd) 

 

if result: 

print("Login successful!") 

else: 

print("Invalid credentials.") 

 

return result 

 

 

# -------- Entry UserData -------- 

class EntryUserData: 

def __init__(self): 

self.entries = [] 

 

def storeEntry(self, content: str, mood: str) -> bool: 

entry = { 

"content": content, 

"mood": MOODS.get(mood, "Unknown"), 

"date": datetime.now().strftime("%Y-%m-%d %H:%M:%S") 

} 

 

self.entries.append(entry) 

return True 

 

def getEntries(self): 

return self.entries 

 

 

# -------- Entry Processor -------- 

class EntryProcessor: 

def validateEntry(self, content: str, mood: str) -> bool: 

return len(content) > 0 and mood in MOODS 

 

 

# -------- Entry Manager -------- 

class DiaryEntryManager: 

def __init__(self, data): 

self.processor = EntryProcessor() 

self.data = data 

 

def createEntry(self): 

content = input("Write your entry: ") 

 

print("\nMood Options:") 

print("1 = Happy") 

print("2 = Excited") 

print("3 = Neutral") 

print("4 = Angry") 

print("5 = Sad") 

print("6 = Content") 

 

mood = input("Choose mood (1-6): ") 

 

if not self.processor.validateEntry(content, mood): 

print("Invalid entry or mood.") 

return 

 

self.data.storeEntry(content, mood) 

print("Entry saved successfully.") 

 

def viewEntries(self): 

entries = self.data.getEntries() 

 

if not entries: 

print("No entries found.") 

return 

 

for entry in entries: 

print("\n--- Entry ---") 

print("Content:", entry["content"]) 

print("Mood:", entry["mood"]) 

print("Date:", entry["date"]) 

 

 

# -------- Main Program -------- 

def main(): 

shared_users = {} 

logged_in = False 

 

register_data = RegisterUserData() 

register_data.users = shared_users 

 

login_data = LoginUserData(shared_users) 

entry_data = EntryUserData() 

 

register = Register(register_data) 

login = Login(login_data) 

diary = DiaryEntryManager(entry_data) 

 

while True: 

print("\n=== Reflecta Diary System ===") 

print("1. Register") 

print("2. Login") 

print("3. Create Entry") 

print("4. View Entries") 

print("5. Logout") 

 

choice = input("Choose an option: ") 

 

if choice == "1": 

register.createUser() 

 

elif choice == "2": 

result = login.login() 

if result: 

logged_in = True 

 

elif choice == "3": 

if not logged_in: 

print("Please login first.") 

else: 

diary.createEntry() 

 

elif choice == "4": 

if not logged_in: 

print("Please login first.") 

else: 

diary.viewEntries() 

 

elif choice == "5": 

logged_in = False 

print("Logged out successfully.") 

 

else: 

print("Invalid choice.") 

 

 

main()
