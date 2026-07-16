# Rule Based AI Bhanu

print(" Welcome to your AI Bhanu ")
print("You can ask m basic questions. Type 'bye' to exit from the Bhanu")

responses = {
    "hello": "Hello. How can i help you",
    "how are you": "I am very fine, Thank you. what about you ",
    "who are you": "I am smart AI Bhanu",
    "what are you doing": "Nothing special, right now, i am talking to you"
    
}

def getResponse(userQuestion):
    userQuestion = userQuestion.lower()
    for eachKey in responses:
        if eachKey in userQuestion:
            return responses[eachKey]
        
    return "i am not able to tell that yet, Sorry"


#take input from user

while True:
    userInput = input("Please ask your question:")
    reply = getResponse(userInput)
    print("Bhanu response: ", reply)

    if "bye" in userInput.lower():
        break

