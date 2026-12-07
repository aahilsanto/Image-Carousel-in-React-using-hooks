# Ex05 Image Carousel
## Date: 07.12.2026

## AIM
To create a Image Carousel using React 

## ALGORITHM
### STEP 1 Initial Setup:
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM

### App.jsx

```jsx


import { useState, useEffect } from 'react'
import './App.css'

function App() {
  const images = [
    {
      url: 'https://images.unsplash.com/photo-1506744038136-46273834b3fb?w=1000',
      title: 'Beautiful Nature',
      description: 'Explore the beauty of mountains and lakes.'
    },
    {
      url: 'https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=1000',
      title: 'Mountain View',
      description: 'Experience the peaceful mountain scenery.'
    },
    {
      url: 'https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1000',
      title: 'Amazing Landscape',
      description: 'Discover beautiful natural landscapes.'
    },
    {
      url: 'https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?w=1000',
      title: 'Sunrise Beauty',
      description: 'Enjoy the wonderful colors of sunrise.'
    },
    {
      url: 'https://images.unsplash.com/photo-1441974231531-c6227db76b6e?w=1000',
      title: 'Forest View',
      description: 'Discover the beauty of green forests.'
    }
  ]

  const [currentIndex, setCurrentIndex] = useState(0)

  const nextImage = () => {
    setCurrentIndex((prevIndex) =>
      (prevIndex + 1) % images.length
    )
  }

  const previousImage = () => {
    setCurrentIndex((prevIndex) =>
      (prevIndex - 1 + images.length) % images.length
    )
  }

  useEffect(() => {
    const interval = setInterval(() => {
      nextImage()
    }, 3000)

    return () => clearInterval(interval)
  }, [])

  return (
    <main className="carousel-page">
      <div className="carousel-container">

        <h1>Image Carousel</h1>
        <p className="subtitle">
          Explore beautiful images with React
        </p>

        <div className="carousel">
          <img
            src={images[currentIndex].url}
            alt={images[currentIndex].title}
            className="carousel-image"
          />

          <button
            className="nav-button previous"
            onClick={previousImage}
            aria-label="Previous image"
          >
            &#10094;
          </button>

          <button
            className="nav-button next"
            onClick={nextImage}
            aria-label="Next image"
          >
            &#10095;
          </button>

          <div className="image-caption">
            <h2>{images[currentIndex].title}</h2>
            <p>{images[currentIndex].description}</p>
          </div>
        </div>

        <div className="indicators">
          {images.map((image, index) => (
            <button
              key={index}
              className={`dot ${currentIndex === index ? 'active' : ''}`}
              onClick={() => setCurrentIndex(index)}
              aria-label={`Go to image ${index + 1}`}
            />
          ))}
        </div>

        <p className="image-count">
          Image {currentIndex + 1} of {images.length}
        </p>

        <p className="auto-text">
          Auto-sliding every 3 seconds
        </p>

      </div>
    </main>
  )
}

export default App

```
### App.css

```css

.carousel-page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 25px;
  background: linear-gradient(135deg, #dbeafe, #ede9fe);
}

.carousel-container {
  width: 100%;
  max-width: 850px;
  padding: 30px;
  background: white;
  border-radius: 20px;
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.12);
  text-align: center;
}

.carousel-container h1 {
  font-size: 32px;
  color: #1e293b;
  margin: 0 0 8px;
  letter-spacing: 0;
  font-weight: 700;
}

.subtitle {
  color: #64748b;
  margin-bottom: 25px;
  font-size: 15px;
}

.carousel {
  position: relative;
  width: 100%;
  height: 420px;
  overflow: hidden;
  border-radius: 15px;
  background: #e2e8f0;
}

.carousel-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.nav-button {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  border: none;
  background: rgba(0, 0, 0, 0.55);
  color: white;
  width: 45px;
  height: 45px;
  border-radius: 50%;
  font-size: 20px;
  cursor: pointer;
  transition: 0.3s;
}

.nav-button:hover {
  background: #2563eb;
}

.previous {
  left: 15px;
}

.next {
  right: 15px;
}

.image-caption {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  padding: 25px 15px 20px;
  color: white;
  background: linear-gradient(transparent, rgba(0, 0, 0, 0.8));
  text-align: left;
}

.image-caption h2 {
  font-size: 24px;
  margin-bottom: 5px;
  color: white;
}

.image-caption p {
  font-size: 14px;
}

.indicators {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-top: 20px;
}

.dot {
  width: 11px;
  height: 11px;
  border: none;
  border-radius: 50%;
  background: #cbd5e1;
  cursor: pointer;
}

.dot.active {
  background: #2563eb;
  transform: scale(1.3);
}

.image-count {
  margin-top: 15px;
  color: #334155;
  font-weight: 600;
  font-size: 14px;
}

.auto-text {
  margin-top: 6px;
  color: #94a3b8;
  font-size: 12px;
}

@media (max-width: 600px) {
  .carousel-container {
    padding: 18px;
  }

  .carousel {
    height: 300px;
  }

  .carousel-container h1 {
    font-size: 25px;
  }

  .image-caption h2 {
    font-size: 19px;
  }

  .image-caption p {
    font-size: 12px;
  }
}

```

## OUTPUT

![alt text](output.png)

## RESULT
The program for creating Image Carousel using React is executed successfully.