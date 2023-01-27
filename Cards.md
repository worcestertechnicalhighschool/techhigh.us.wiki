# General
Cards are utilized to present data or to serve as a more interesting button. There are cards for faculty, academics, technical areas, and transitions to other pages. 

Every set of cards should have a card container section that holds the cards. Every card is made up of an image with a hover effect, and the card's content which consists of the card's title, it's description, and a button.

```css


```

# card--full-cover
Full cover cards are cards that have an image fully covering the card with the card content being on top of the image and hover effect. This is used on the landing/front page and a variation of full cover cards are used on the shop academy pages.

```html
<div class="card card--full-cover">
        <img src="https://wordpress.techhigh.us/wp-content/uploads/2022/03/about-picture-2.jpg" alt="Admissions">
        <div class="card-content">
          <h2 class="card-title">Admission</h2>
          <p class="card-description">Interested in applying?</p>
          <a class="btn btn--ghost" href="/learn-more/admissions/">Apply here!</a>
        </div>
      </div>
```

```scss
&.card--full-cover {
        padding: 50px 0;
        img{
            position: absolute;
            z-index: 1;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: center center;
            transition: $soft;
            
        }
        &:hover {
            img {
                transform:scale(1.1)
            }
            &::before {
                background-color: rgba(0,0,0,0.4);
            }
        }

        .card-content {
            position: relative;
            z-index: 3;
            color: $white;
            text-transform: capitalize;
            .card-title {
                color: $white;
            }
            .card-description{
                text-transform: capitalize;
                font-size: 1.5em;
            }
            
        }

        &::before {
            content:'';
            position:absolute;
            z-index: 2;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.7);
            transition: $soft;
        }
}
```

![image](https://user-images.githubusercontent.com/83359955/214884476-a85f4592-d537-42ae-ab0f-987d8c129d47.png)

## card--technical-areas

Very similar to the full cover cards but the cards don't have titles or descriptions, only with buttons. 

```html
<div class="card card--academics">
        <div class="image-container">
          <img src="{{ acad.featured_image }}">
        </div>
        <div class="card-content">
          <h2>{{ acad.title }}</h2>
            <div class="shop-list">
              {% assign acad_collection = acad.slug | replace: "-", "_" %}
              {% for shop in site[acad_collection] %}
                  <div>
                  <a class="shop-links" href="{{ shop.url }}">{{ shop.title }}</a> 
                  </div>
                  
              {% endfor %}
              
            </div>
            <a class="btn btn--click" href="{{ acad.url }}">Learn More</a>
        </div>
      </div>
```
```scss
&.card--technical-areas{
            // margin: 0;
            max-width: 550px;
            height: 370px;
            padding: 50px;

            .card-content{
                min-height: 200px;
                display: flex;
                flex-direction: column;
                align-items: center;
                justify-content: center;
                .btn--ghost {
                    font-size: 1em;
                }
            }
        }
```
![image](https://user-images.githubusercontent.com/83359955/214914929-e4ae2b6e-5819-4817-8d79-f25333bc3c56.png)


# card--faculty

Faculty cards are unlike any of the previous cards. They're the only cards without hover effects and have classes in addition to the regular card-title and card-description.
```html
              <div class="staff"> <!--for each individual staff-->
                <img src="{{ faculty.image_url }}" alt='{{ faculty.first_name }} {{faculty.last_name}}'> <!--Their image-->
                <p class="name card-title">{{ faculty.first_name }} {{ faculty.last_name }}</p> <!--their name-->
                <p class="title card-description">{{ faculty.title }}</p><!--Their staff role/title-->
                <p class="email card-description"><a href="mailto:{{ faculty.email }}">{{ faculty.email }}</a></p> <!--their email-->
              </div>
```

```scss
    &.card--faculty{
        
        padding: 50px 0;
        text-align: center;
        display: flex;
        flex-direction: row;
        justify-content: space-evenly;
        width: 350px;
        margin: auto;
        img{
            border-radius: 40px;
        }
        .card-title{
            font-weight: bold;
        }
        .staff img {
            width: 240px;
            height: 320px;
            object-fit: cover;
        }
    }
```
![image](https://user-images.githubusercontent.com/83359955/214884657-921d9020-cbd8-4546-b65e-4b26c85eb6d5.png)
![image](https://user-images.githubusercontent.com/83359955/214884731-79db6310-fdb8-419a-8042-7cb8b7b6c526.png)
