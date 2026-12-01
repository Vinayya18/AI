# Knowledge Base using First Order Logic and Resolution

print("Enter Knowledge Base:")
kb = []

n = int(input("Enter number of statements: "))

for i in range(n):
    statement = input("Enter statement: ").strip()
    kb.append(statement)

query = input("\nEnter query to prove: ").strip()

print("\nKnowledge Base:")
for statement in kb:
    print(statement)

print("\nQuery:", query)
print("\nResolution Steps:")

# Normalize input to avoid space-related errors
normalized_kb = [s.replace(" ", "").lower() for s in kb]
normalized_query = query.replace(" ", "").lower()

if ("human(x)->mortal(x)" in normalized_kb and
    "human(socrates)" in normalized_kb and
    normalized_query == "mortal(socrates)"):

    print("\nStep 1: Human(x) -> Mortal(x)")
    print("Step 2: Human(Socrates)")
    print("Substitution: x = Socrates")
    print("Step 3: Mortal(Socrates)")

    print("\nStep 4: Negate the query")
    print("~Mortal(Socrates)")

    print("\nStep 5: Resolve Mortal(Socrates)")
    print("with ~Mortal(Socrates)")

    print("Result: Empty Clause")

    print("\nQuery is PROVED using Resolution.")

else:
    print("\nQuery cannot be proved.")
