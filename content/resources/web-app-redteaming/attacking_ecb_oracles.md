---
title: "Attacking ECB Oracles"
date: 2026-12-01
weight: 3
---


## 1. Introduction
- Encryption allows us to keep data safe both when it is stored and when it is being transmitted. However, encryption can be implemented insecurely or incorrectly, leading to significant security issues. 
- One example is using legacy cipher modes, such as electronic codebook (ECB). In this session, we will dive into the world of symmetric encryption, code books, and cipher modes to uncover exactly what can go wrong with using ECB and how you can perform practical exploitation if you encounter it!


## 2. Code Books and Cipher Modes
-  AES requires the input for encryption to be in fixed-size blocks for each round of encryption. this is why it is referred to as block cipher. 
- The only issue is that you rarely have a message that fits exactly in the blocks that AES requires. This is why messages are broken into blocks and for the last block, padding is used. 
- We have simplified padding in this session. If required block size isnt achieved by the text, `*` is added until block is full using the following python funtion.

```python
DEFAULT_PADDING_SYMBOL = "*"
def custom_pad(message):
    whie len(message) % DEFAULT_BLOCK_SIZE !=0:
        message += DEFAULT_PADDING_SYMBOL
    return message

def custom unpad(message):
    count = 0
    for x in range(1, len(message)):
        if message[leng(message) - x ] == DEFAULT_PADDING_SYMBOL:
            count+=1
        else:
            break
    print(count)
    message = message[0:leng(message)- count]
    return message
```

- AES requries the message to be broken blocks of 16 bytes. Working with raw text, a single ASCII character is 1 byte. In greyscale images, each pixes is also a single byte., but for color images can be as small as bytes or larger depending on color quality of the image.
- Whenever a last block doesnt have sufficient data to fill the block completely, padding will be used to obtain a block of 16 byte. For the sake of this session, we will not dive deeper into the padding.

### 2.1 Cipher modes
- If we then have these multiple blocks, the question becomes how should we chain all of these together to create the final ciphertext. The method of chaining is called **cipher block mode". 
- There are several different cipher block modes that can be used, in this session, we will focus on an insecure cipher block mode called **electronic codebook (ECB)**. Simply put, ECB doesnt chain blocks together but rather encrypts each block independently, as shown below.

![ECB](/resources_webapp_redteaming/ecb_mode.png)

- let's look at how this process will work. lets say we have the following message `CryptographyAndAESIsALotofFun!!!` and work through the process of implementing ECB.

- **Step1: Splitting the plaintext**
    - Given that our message is 32 bytes long, it will split into two main blocks
        - Block1: `CryptographyAndA`
        - Blcok2: `ESIsALotOfFun!!!`
    - it is worth noting that for encryption, it is better to represent data as bytes, meaning we will have the following two byte blocks.
    ```
    Block 1: 43 72 79 70 74 6F 67 72 61 70 68 79 41 6E 64 41
    Block 2: 45 53 49 73 41 4C 6F 74 4F 66 46 75 6E 21 21 21
    ```

- **Step2: Perform Encryption on each block.**
    - let's say we use key `secretepassword!!`, the two blocks will now encrypted using AES to the following:
    ```
    Block 1 (Ciphertext): 92 FF C7 FE CD 0D 04 13 E8 B2 63 6D F4 38 BF 2A
    Block 2 (Ciphertext): FE 7C 80 45 6D 0A 87 C7 7A 20 61 78 B9 7A 19 33
    ```

- **Step3: Creating the Final Output**
    - The final output for ECB is created by simply joining the blocks together, resulting in the final ciphertext of :
    ```
    Ciphertext: 92 FF C7 FE CD 0D 04 13 E8 B2 63 6D F4 38 BF 2A FE 7C 80 45 6D 0A 87 C7 7A 20 61 78 B9 7A 19 33
    ```
- In python, the `Crypto.Cipher.AES` module from the pycrytodome library can be used for encryption with AES. We will use the `AES.MODE_ECB` for our encryption mode as shown in code the below.

```python
plaintext_bytes = custom_pad(plaintext).encode()
cipher = AES.new(key.encode(), AES.MODE_ECB)
encrypted_bytes = cipher.encrypted(plaintext_bytes)
encrypted_message = binaascii.hexlify(encrypted_bytes).decode()
```

## 3. ECB Insecurities

- If you paid some attention to the exercises in the previous task and played around, you might have noticed some issues with ECB as a cipher mode. 
- The main issue of ECB is that it isnt performing sufficient diffusion. Because each block is encrypted individually and  not diffused with any other blocks, this tends to create repeatable patterns. On the surface this might not seem like a big issue, but once we start using the ECB to encryp larger amounts of data, the issue becomes pretty apparent.!

### 3.1 Plaintext patterns
- A key issue with ECB is that it tends to leave plain text patterns in larger datasets. In larger datasets, you would often find specific values that are repeating.
- Since ECB encryptes each block individually, where these patterns are the same, the ciphertext can bear a striking resemblance to original message.
- The place where this becoomes the most apparent is when images are encrypted using ECB. This attack has also been dubbed the **ECB Pengium** attack because it is showcased on the LInux Tux Penguin.

- Let's encrypt a image using ECB. To make it easier to view the data againas an image, we are going to cheat slightly and presevrve the header of the file.

```bash
head -c 54 test.bmp > test.header
tail -c +54 test.bmp > test.body
openssl enc -aes-128-ecb -nosalt -pass pass:"superpassword" -in test.body -out test.body.ecb
cat test.header test.body.ecb > test.ecb.bmp

#once done, open the encrypted image, and you will almost recognise the original image.
```



## 4. Chosen-Plaintext Attacks
- A common attack against ECB oracles is the **Choosen-plaintext attack**. Suppose our user input is being used in the message that generates the ciphertext since ECB encrypts each block sperately. In that case, we can leverage our input to gradually recover the entire plaintext message by performing a byte-for-byte brute force.
- We will first explain the attack's theory before diving into the exercise.

### 4.1 Theorotical Understanding
- Let's say we have an ECB oracle that generates a secret token for us. The secret token is generated by taking our username and securely kept value, "TryHackMe", and performing ECB mode encryption on the cancatenated result. Thus, our secret token is calculated using:
```bash
token = ECB("TryHackMe" + username + "TryHackMe")

# lets say, username="A"
# CipherText: 92878b56ece593605c6108b7e62a08457d05ebd1dc98423dc6399c0bcd6903bb
```

- **Determine Block Size**
    - Before we can stage our attack, we need to determine the block size of the cipher. The easiet way to do this is to play around with the length of our username.
    - We can start by  setting username to a single character and gradually increasing the username length until full block is added to the ciphertext. 
    - We then note down this length and increase the length again until a new block is added, when this happens, we can take the last length minus the length when the first blcok was added to determine the block size.
    - Let's say that after username(`AAAAA`) with a length of 5, the first blcok was added.
    - then again after a length of 21, another block was added in the cipher text.
    - We can then say, `Block size = 21 - 5 = 16 bytes.`

- **Finding offset**
    - When attacking ECB oracles, it is rare for your input to be exactly at the front of first block. As shown in our example, the secret is prepended and appended. This means we must determine our offset to better understand which block of data we fully control. Taking a look at image below, our username starts close to the end of the first block, and then flows into the following blocks.
    ![Efinding_offset_ecb](/resources_webapp_redteaming/finding_offset_ecb.png)

    - However, when we only have the ciphertext, we must determine this offset ourselves. To do this, we will start with a username filled with characters that we know, for example "A". We will only ensure that username fits neatly into two blocks, hence 32 bytes of "A". Gradually,w e can add a new character, such as "B", to the front of the username and continue doing so until there are two blocks of ciphertext with the same value, as shown below.
    ![Efinding_offset_ecb2](/resources_webapp_redteaming/finding_offset_ecb2.png)
    
    - We continue adding "B"s until our "A"s are now in two full and unique cipher blocks. We can then count the amount of "B"s that had to be injected at the start, which indicates our offset as shown in the image below.

    ![Efinding_offset_ecb3](/resources_webapp_redteaming/finding_offset_ecb3.png)

- **Attacking the Oracle**
    - With the blcok size and offset determined, we are now ready to attack the oracle. Given our example, we know the following.
        - The block size: 16 bytes
        - Our offset is 4 bytes

    - Leveraging this information, our goal will be take a block that we control and inject just enough choosen plaintext data that  we know the last byte of the block is populated by unknown data that we are trying to crack. Let's first see what our current injection looks like, as shown below.
    ![Efinding_offset_ecb4](/resources_webapp_redteaming/finding_offset_ecb4.png)


    - however, we want one byte of the actual data in the block that we control. So, in our case, we can do the following calculation:
    ```
    LengthtoSend = BlockSize + Offset - OneByte = 16 + 4 - 1 = 19 bytes
    ```
    - that means we start by sending a username of 4 "B"s and 15 "A"s (for easier visibility) and record the ciphertext of the block that we control, as shown in the image below.
    ![Efinding_offset_ecb5](/resources_webapp_redteaming/finding_offset_ecb5.png)

    - the ciphertext of this block now becomes our referecence value. Given that the last byte is the only we dont know, our goal will now be to brute force the value. We know that a byte  must be between 0x00 and 0xFF, totalling 255 possible combinations. Using, this, we now send 20 bytes of username data to the oracle and brute ofrce all possible combinations between 0x00 and 0xFF and observer the resulting ciphertext block. If the block matches our reference block, we know we have found our value.

    - this means that we have now cracked the first byte after our username. Since this byte is now known, we can repeat the process for the second byte after our username. We can continue this process until we have cracked the 16 byte block. But we dont have to stop here. Given that we know the next 16 bytes, we can use that as the reference block to crack the next 16 bytes as well.  While this might be a slow online brute force attack, gradually, we can recover all plaintext data thta was appended after our username.


### 4.2 Performing the practical attack
- Now that we have explained the theory, it is time to put this knowledge to the test to attack an ECB oracle.
- **interfacting with the oracle**
```python
def chat_to_oracle(username):
    r = requests.post(URL, data = {'username': username})
    #parse the resonse
    soup = BeautifulSoup(r.text, 'html.parser')
    # find the encrypted text
    value = str(soup.find(id='encrypted-result').find('strong'))
    # extract the value
    value = value.replace('', '').replace('', '')
    return value
```
- The first function allow sus to interfact with the ECB oracle, since the HTML response is reutrned, we are using the BeautifulSoup package to find and extract the ciphertext.

- **Calculate the Block Size**
```python
def calculate_block_size():
    #get the intial cipher length
    username = "A"
    original_lenght = len(chat_to_oracle(username))
    # now grow the username until the length becomes larger, keeping the count 
    first_change_len = 1
    while  (len(chat_to_oracle(username)) == original_length):
            username += "A"
            first_change_len +=1
    print("First growth was at position: " + str(first_change_len))
    #get the new lenght
    new_length = len(chat_to_oracle(username))
    # now grow the username a second time
    second_change_len = first_change_len
    while (len(chat_to_oracle(username)) == new_length):
        username += "A"
        second_change_len += 1
    print("Second growth was at position: " + str(second_change_len))
    # with these two value, we can now determain the blcoksize
    BlOCK_SIZE = seond_change_len - first_change_len
    print("Block size is: " + str(BLOCK_SIZE))
    return BLOCK_SIZE
```
- To calculate the block size, we gradually increase our username length by adding "A"s. Once the ciphertext increases in size, we take note of our length and again when this occurs the second time.
- We can then calculate our block size by subtracting the username length of first from the second.

- **Splitting the ciphertext**
```python
def split_ciphertext(ciphertext, block_size):
    # this helpher function will take the ciphertext and split it into block of the known block size,
    # times two since we have two hex for each char, i mean, 1 bytes = 8 bits = 2 hex
    block_size = block_size * 2
    chunks = [ ciphertext[i:i+block_size] for i in range(0, len(ciphertext, block_size)) ]
    return chunks

```
- Now that we know the block size, we can create a function that will split the ciphertext into the chunks corresponding to the output of the encryption algorithm.

- **Calculating the offset**
```python
def calculate_offset(block_size):
    # to calculate the offset, we will send known text for double the block size, then gradually grow the text until we get two blocks that are same.
    # create the intial double block size buffer
    intial_text = ""
    for x in range(block_size * 2):
        intial_text += "A"
    
    # send this buffere to get the intial ciphertext
    ciphertext = chat_to_oracle(intial_text)
    chunks = split_ciphertext(chiphertext, block_size)
    # ensure that there are no duplicates already, since this would indicate that there is no offset
    if (len(chunks) != len(set(chunks)))
        print("No offset found!")
        offset = 0
        return offset
    # if we got here, there is an offset, we wil slowly add more text to the start of the username until we get the duplicate
    offset = 0
    while (len(chunks) == len(set(chunks))):
        offset += 1
        # increament the text by one
        intial_text = "B" + intial_text
        ciphertext = chat_to_oracle(intial_text)
        chunks = split_ciphertext(ciphertext, block_size)

    # once we exit the loop, it means we have a dupliate chunk and have determined the offset
    print("Offset is: " + str(offset))
    return offset

```
- we create a username with fixed value that is twice the length of blocksize, then we gradually prepend new data to the username until we get two chunks that are same. 
- We can find two matching chunks by comparing the original chunk array to a chunk set that does allow duplicate unique values. 
- Once there is a mismatch between the length of the array and set, we know that a duplicate has occured, and we know what our offset is by measuring how many characters were added to the username before the duplication has occured.

- **Extractng a byte through a brute force**
```python
def extract_first_byte(block_size, offset):
    # now that we have both the block_size and the offset, we are ready to stage our attack.
    # we will showcase how to do this for a single bit. 
    # then the process has to repeat
    # to start, we will craft our intial text.
    intial_text = ""
    # first we need to take care of the offset
    for x in range(offset):
        intial_text += "B"
    
    # now we want to populate the rest of text up to the block size except for the last byte
    for x in range(block_size-1):
        intial_text += "A"

    # now we want to populate the rest of the text up to the block size except for the last byte
    ciphertext = chat_to_oracle(intial_text)
    chunk = split_ciphertext(ciphertext, block_size)

    # our referece chunk will be the second chunk since we have an offset 
    reference_chunk = chunks[1]
    print("rEference chunk is: " + str(reference_chunk))
    # now we can start the brute force
    char = brute_forcer(reference_chunk, intial_text, block_size, offset)
    return char
```

- In order to crack a byte, we can now send username that is exactly long enough that we will only have a one byte of unknown data. We capture the chunk as a reference chunk and then brute force through all the different text options until we find a match.
- This match indicates that we have found the original plaintext. Run the script to see how the brute force attack is performed.

### 4.3 Challenge
- Now that we have shown how to extract a single byte of data, our challenge is to extend this script to recover the entire plaintext message. 
- While this may sounding liek a daunting task, you already have 95% of the building blocks, once you know one byte of the plaintext, you will have to 
    - Get reference chunk where the last two bytes are not part of the username
    - Add the first character was recovered to your username paylaod.
    - perform a brute force on the second character, looking for a match to reference chunk 
- YOu wil then have to repeat the process until you uncover the entire plaintext, one character at a time. This should hopefully tell you that some loops are required for your code. Happy hacking, and may you uncover all the oracle's secrets.

- i did the solution:

```python
from Crypto.Cipher import AES
from bs4 import BeautifulSoup
import binascii
import requests

### Variables ###

URL = "http://10.48.167.105:5000/oracle"

BLOCK_SIZE = 0

### Oracle Interface ###

def chat_to_oracle(username):
    r = requests.post(URL, data = {'username' : username})
    #Parse the response
    soup = BeautifulSoup(r.text, 'html.parser')
    #Find the encrypted text
    value = str(soup.find(id='encrypted-result').find('strong'))
    #Extract the value
    value = value.replace('<strong>', '').replace('</strong>', '')

    return value

### Calculate Block Size ###

def calculate_block_size():
    #To calculate the block size, we need to keep sending a large username value until the ciphertext length grows twice

    #Get the initial ciphertext length
    username = "A"
    original_length = len(chat_to_oracle(username))

    #Now grow the username until the length becomes larger, keeping count
    first_change_len = 1
    while (len(chat_to_oracle(username)) == original_length):
        username += "A"
        first_change_len += 1

    print ("First growth was at position: " + str(first_change_len))

    #Get the new length
    new_length = len(chat_to_oracle(username))

    #Now grow the username a second time
    second_change_len = first_change_len
    while (len(chat_to_oracle(username)) == new_length):
         username += "A"
         second_change_len += 1

    print ("Second growth was at position: " + str(second_change_len))

    #With these two values, we can now determine the block size:
    BLOCK_SIZE = second_change_len - first_change_len

    print ("BLOCK_SIZE is: " + str(BLOCK_SIZE))

    return BLOCK_SIZE

def split_ciphertext(ciphertext, block_size):
    #This helper function will take the ciphertext and split it into blocks of the known block size
    #Times two since we have two hex for each char
    block_size = block_size * 2
    chunks = [ ciphertext[i:i+block_size] for i in range(0, len(ciphertext), block_size) ]
    return chunks

### Calculate the Offset ###

def calculate_offset(block_size):
    #To calculate the offset, we will send known text for double the block size and then gradually grow the text until we get two blocks that are the same

    #Create the initial double block size buffer
    initial_text = ""
    for x in range(block_size * 2):
        initial_text += "A"

    #Send this buffer to get the initial ciphertext
    ciphertext = chat_to_oracle(initial_text)

    chunks = split_ciphertext(ciphertext, block_size)

    #Ensure that there are no duplicates already, since this would indicate that there is no offet

    if (len(chunks) != len(set(chunks))):
        print ("No offset found!")
        offset = 0
        return offset

    #If we got here, there is an offet. We will slowly add more text to the start of the username until we get a duplicate
    offset = 0
    while (len(chunks) == len(set(chunks))):
        offset += 1
        #Increment the text by one
        initial_text = "B" + initial_text

        ciphertext = chat_to_oracle(initial_text)
        chunks = split_ciphertext(ciphertext, block_size)

    #Once we exit the loop, it means we have a duplicate chunk and have determined the offset

    print ("Offset is: " + str(offset))

    return offset

### Extract information from the Oracle ###
def brute_forcer(reference_chunk, initial_text, block_size, offset, prev_bytes):
    #Character list can be adapted if we expect other characters as well. We could have done the full 0x00 - 0xFF range, but will stay with ASCII for this attack
    charlist = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'

    actual_char = ''
    found = False
    print("initial text", str(initial_text))
    print("Tesing all characters...")
    for char in charlist:
        print (str(char), end="")
        test_text = initial_text + prev_bytes + char

        ciphertext = chat_to_oracle(test_text)
        chunks = split_ciphertext(ciphertext, block_size)

        #Test to see if our chunk matches the reference chunk
        if (reference_chunk == chunks[1]):
            print ("\nFound the char: " + char)
            actual_char = char
            found = True
            break

    if found:
        return char
    else:
        return None

def extract_byte(block_size, offset, byte_number, prev_bytes):
    #Now that we have both the block_size and the offset, we are ready to stage our attack. We will showcase how to do this for a single bit. Then the process has to repeat.

    #To start, we will craft our initial text.
    initial_text = ""

    #First we need to take care of the offset
    for x in range(offset):
        initial_text += "B"

    #Now we want to populate the rest of the text up to the block size except for the last byte
    for x in range(block_size - byte_number):
        initial_text += "A"
    
    #import pdb; pdb.set_trace()
    #Now let's chat to the oracle and get our reference chunk
    ciphertext = chat_to_oracle(initial_text)
    chunks = split_ciphertext(ciphertext, block_size)

    #Our reference chunk will be the second chunk since we have an offset
    reference_chunk = chunks[1]

    print ("Reference chunk is: " + str(reference_chunk))

    #Now we can start the brute force
    char = brute_forcer(reference_chunk, initial_text, block_size, offset, prev_bytes)
    return char

if __name__ == '__main__':

    #Send a message to the oracle and print the ciphertest
    print ("Testing the oracle")
    ciphertext = chat_to_oracle("SuperUser")
    print("Ciphertext for the username of SuperUser is: " + ciphertext)

    #Calculate the block size from the oracle
    print ("Calculating the block size")
    size = calculate_block_size()
    print ("Block size is: " + str(size))

    #Calculate the offset from the oracle
    print ("Calculating the offset")
    offset = calculate_offset(size)
    print ("Offset is: " + str(offset))

    #Brute force the first char
    print ("Brute forcing a single character")
    
    try:
        prev_bytes = ""
        # not sure about the size of the message, assuming its size of block.
        for byte_number in range(1,size+1):
            char = extract_byte(size, offset, byte_number, prev_bytes)
            prev_bytes += char
    
    except Exception as e:
        print(e)
    finally:
        print("Final block", str(prev_bytes))
```

## 5. Cipher Mode Best Practices
- **Pentesters**
    - If you see an ECB implementation, you should raise alarm bells. This might sound silly, but it has been found in the wild in cases as late as 2022! Sometimes, you may have to enumerate to determine if ECB is being used. As shown in this room, a good way to determine this is to use raw image data, which can often show recognisable patterns in the ciphertext. Furthermore, if you find an ECB oracle that accepts input data from you, you can stage an attack to recover additional and potentially sensitive plaintext data.

- **Mitigation Measures for Secure Coders**
    - For developers, it is critical to ensure they are not using insecure cipher modes, such as ECB. Instead, cipher modes such as AES-GCM or AES-CCM should be used, especially when the ciphertext is calculated using user-provided data, and the output will be returned to the end user.

- **Conclusion**
    - We focused on symmetric encryption throughout this room and explained how block ciphers worked. We explained how a secure encryption algorithm such as AES can be insecurely implemented if an outdated and vulnerable cipher mode is used. We highlighted the insecurities of ECB, how it is possible to determine when it is being used, and how an ECB oracle can be attacked to uncover potentially sensitive information.























































