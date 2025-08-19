# AI Hashtag Generator

An intelligent web application that analyzes uploaded images using OpenAI's GPT-4o-mini vision model to generate 30 relevant hashtags for social media content. Features an interactive web interface with real-time image preview and selectable hashtag management.

## 📷 Features

- **AI-Powered Image Analysis**: Uses OpenAI's GPT-4o-mini vision model for content understanding
- **Smart Hashtag Generation**: Automatically generates exactly 30 relevant hashtags per image
- **Interactive Selection System**: Click-to-select hashtags with visual feedback
- **Real-time Image Preview**: Instant preview of uploaded images before processing
- **Base64 Image Processing**: Secure image handling and transmission
- **Responsive Design**: Clean, modern UI with mobile-friendly layout
- **Copy-Ready Output**: Selected hashtags formatted for easy copying to social media

## 🛠 Tech Stack

- **Backend**: Flask (Python web framework)
- **AI/ML**: OpenAI GPT-4o-mini Vision API
- **Frontend**: HTML5, CSS3, JavaScript
- **Image Processing**: Base64 encoding for secure transmission
- **Environment Management**: python-dotenv for configuration

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/machapraveen/AI-Hashtag-Generator.git
cd "AI Hashtag Generator"
```

2. Install required dependencies:
```bash
pip install flask requests python-dotenv
```

3. Set up your OpenAI API key:
```bash
# Create a .env file in the project root
echo "OPENAI_KEY=your-openai-api-key-here" > .env
```

## 🚀 Usage

1. Start the Flask application:
```bash
python app.py
```

2. Open your browser and navigate to `http://localhost:5000`

3. Upload an image using the file input
4. Click "Generate" to analyze the image
5. Select desired hashtags by clicking on them
6. Copy the selected hashtags from the text area

## 🎯 How It Works

### Backend Processing

```python
def encode_image(image_path):
    with open(image_path, "rb") as image_file:
        return base64.b64encode(image_file.read()).decode('utf-8')

# OpenAI Vision API call
payload = {
    "model": "gpt-4o-mini",
    "messages": [
        {
            "role": "system",
            "content": "You are a hashtag generation model. When you get an image as input, your response should always contain exactly 30 hashtags separated by commas."
        },
        {
            "role": "user",
            "content": [
                {
                    "type": "image_url",
                    "image_url": {"url": f"data:image/jpeg;base64,{base64_image}"}
                }
            ]
        }
    ],
    "max_tokens": 300
}
```

### Frontend Interaction

```javascript
function toggleHashtag(hashtag, index) {
    const textarea = document.getElementById("selected-hashtags");
    const button = document.getElementById(`hashtag-${index}`);
    let selected = textarea.value.split(' ').filter(h => h.trim());
    
    if (selected.includes(hashtag)) {
        selected = selected.filter(h => h !== hashtag);
        button.classList.remove('selected');
    } else {
        selected.push(hashtag);
        button.classList.add('selected');
    }
    
    textarea.value = selected.join(' ');
}
```

## 🎨 UI Components

### Image Upload Section
- File input with image format validation
- Real-time image preview functionality
- Generate button with loading states

### Hashtag Display
- Grid layout for hashtag buttons
- Visual selection indicators
- Hover effects and responsive design

### Results Management
- Read-only textarea for selected hashtags
- Space-separated format for easy copying
- Clear visual distinction between selected/unselected hashtags

## 🔧 Configuration

### Environment Variables
```
OPENAI_KEY=your-openai-api-key-here
```

### Supported Image Formats
- JPEG/JPG
- PNG
- GIF
- BMP
- WebP

## 📊 API Integration

The application integrates with OpenAI's Chat Completions API using the vision-capable GPT-4o-mini model:

- **Model**: gpt-4o-mini (cost-effective vision model)
- **Max Tokens**: 300 (optimized for hashtag generation)
- **System Prompt**: Specifically tuned for generating exactly 30 hashtags
- **Image Format**: Base64-encoded JPEG with proper MIME type headers

## 🎭 Example Usage

1. **Upload Image**: Select a photo from your device
2. **Generate**: The AI analyzes the image content
3. **Results**: Receive 30 contextual hashtags like:
   - #photography #nature #sunset #landscape
   - #beautiful #colors #peaceful #outdoors
   - #instagram #photooftheday #naturelover

4. **Select**: Click on relevant hashtags for your post
5. **Copy**: Use the selected hashtags in your social media posts

## 🔮 Future Enhancements

- Multiple image upload support
- Hashtag popularity scoring
- Social platform-specific optimization
- Custom hashtag categories
- Batch processing capabilities
- User accounts and saved preferences

## 👨‍💻 Author

**Macha Praveen**
- GitHub: [@machapraveen](https://github.com/machapraveen)

## 📄 License

This project is open source and available under the MIT License.
