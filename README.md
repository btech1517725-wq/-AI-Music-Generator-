# 🎵 AI Music Generator Using LSTM

## 📌 Project Overview

The **AI Music Generator Using LSTM** is a deep learning-based project that generates new musical sequences by learning patterns from existing MIDI files.

Music is a combination of patterns, notes, chords, rhythm, and sequences. This project uses Artificial Intelligence and Deep Learning techniques to understand musical patterns and generate new music automatically.

The system uses an **LSTM (Long Short-Term Memory)** neural network, a type of Recurrent Neural Network (RNN), to learn relationships between musical notes. After training on MIDI data, the model predicts subsequent notes and creates a new musical sequence.

The generated sequence is then converted into a MIDI file that can be played using compatible music software.

This project was developed as part of the **Code Alpha Internship – Task 2 (AI)**.

---

## 🎯 Project Objectives

The main objectives of this project are:

- To understand the application of Artificial Intelligence in music generation.
- To explore Deep Learning and LSTM neural networks.
- To process and extract musical information from MIDI files.
- To train a neural network using existing musical sequences.
- To generate new musical patterns using a trained AI model.
- To understand how sequential data can be used in machine learning applications.

---

## ⚙️ Technologies Used

The project uses the following technologies and libraries:

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| TensorFlow | Deep learning framework |
| Keras | Building and training the neural network |
| LSTM | Learning sequential musical patterns |
| NumPy | Numerical operations and data preprocessing |
| music21 | Reading, analysing, and creating MIDI music |
| MIDI | Musical data input and generated output |

---

## 🧠 How the Project Works

The music generation process is divided into several stages.

### 1. MIDI Dataset Collection

The system collects MIDI files from the dataset directory.

MIDI files contain musical information such as notes, pitches, and chords. These files are used as training data for the AI model.

### 2. Musical Note Extraction

The `music21` library is used to read and process MIDI files.

The program extracts:
- Individual musical notes.
- Chord information.
- Musical sequences.

The extracted musical elements are converted into a format that can be processed by the neural network.

### 3. Data Preprocessing

Before training, the extracted notes are converted into numerical values.

The program:
- Identifies unique musical elements.
- Assigns numerical values to notes.
- Creates sequences of 100 musical elements.
- Uses the next musical element as the prediction target.
- Converts the output into categorical format.

This allows the neural network to learn patterns from sequential musical data.

### 4. LSTM Model Development

The project uses an LSTM-based neural network developed with TensorFlow and Keras.

The model architecture includes:
- LSTM layers with 256 units.
- An additional LSTM layer with 128 units.
- Dropout layers to help reduce overfitting.
- A Dense layer with ReLU activation.
- An output Dense layer with Softmax activation.

The model uses:
- **Optimizer:** Adam
- **Loss Function:** Categorical Crossentropy
- **Training Epochs:** 30
- **Batch Size:** 64

### 5. Model Training

The prepared musical sequences are provided to the LSTM network.

During training, the model learns relationships between previous notes and the next musical element.

The trained model is saved as:

`music_generator_model.keras`

### 6. Music Generation

After training, the model selects an initial sequence from the training data.

It predicts the next musical element repeatedly and uses each prediction to generate the following one.

The script is configured to generate up to 300 musical elements.

### 7. MIDI File Creation

The predicted musical sequence is converted into notes and chords.

Using `music21`, the program creates a new MIDI file:

`generated_music.mid`

The generated file can be played using MIDI-compatible music applications.

---

## 📂 Project Structure

```text
CODE-ALPHA-INTERNSHIP-TASK-2-AI/
│
├── Install required libraries
│
├── MIDI files:
│
├── Main technologies
│
├── music_generator.py:
│
└── project work
```

**Main Python Script:** `music_generator.py`

**Generated Output:** `generated_music.mid`

**Saved Model:** `music_generator_model.keras`

The model and output files are created when the program runs successfully.

---

## 📥 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/btech1517725-wq/CODE-ALPHA-INTERNSHIP-TASK-2-AI.git
```

### Step 2: Navigate to the Project Directory

```bash
cd CODE-ALPHA-INTERNSHIP-TASK-2-AI
```

### Step 3: Install Required Libraries

```bash
pip install numpy music21 tensorflow
```

### Step 4: Prepare the MIDI Dataset

Create a folder named:

```text
midi_dataset
```

Place your `.mid` or `.midi` files inside this folder.

The program uses this folder to collect musical data for training.

### Step 5: Run the Python Script

```bash
python music_generator.py
```

After successful execution, the program trains the model and generates a MIDI output file.

---

## 📊 Expected Output

After running the program successfully, the following files are expected:

| File | Description |
|---|---|
| `music_generator_model.keras` | Trained LSTM model |
| `generated_music.mid` | AI-generated musical sequence |

The generated MIDI file can be opened in compatible music software to listen to the output.

**Note:** The quality of generated music depends on the size, quality, and variety of the MIDI training dataset.

---

## 🚀 Applications

AI-based music generation has several potential applications:

- Automatic music composition.
- Music production and experimentation.
- AI-assisted creative applications.
- Educational tools for learning music.
- Research in Artificial Intelligence and Deep Learning.
- Exploring the relationship between machine learning and creative systems.

---

## 📚 Learning Outcomes

Through this project, the following concepts can be explored:

- Fundamentals of Artificial Intelligence.
- Introduction to Deep Learning.
- Recurrent Neural Networks (RNN).
- Long Short-Term Memory (LSTM).
- Sequential data processing.
- MIDI file processing.
- Neural network training and prediction.
- Music generation using machine learning.

---

## 🔮 Future Improvements

The project can be extended with additional features:

- Develop a user-friendly graphical interface.
- Support different musical genres.
- Improve the quality and diversity of generated music.
- Experiment with different neural network architectures.
- Add controls for music length and generation settings.
- Explore Transformer-based music generation models.
- Build a web-based AI music generation application.

---

## 👨‍💻 Project Information

**Project Name:** AI Music Generator Using LSTM  
**Domain:** Artificial Intelligence and Deep Learning  
**Programming Language:** Python  

---

## ⭐ Acknowledgement

This project was developed as part of the Code Alpha Internship Task. It provided an opportunity to explore practical applications of Artificial Intelligence, Deep Learning, and LSTM neural networks.

The project helped in understanding how machine learning models can learn sequential patterns and apply them to creative tasks such as automatic music generation.

---

## 📬 Connect

**GitHub:** https://github.com/btech1517725-wq
