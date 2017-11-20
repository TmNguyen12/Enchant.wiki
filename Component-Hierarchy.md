Component Hierarchy
To be reviewed concurrently with [Wireframes](https://github.com/TmNguyen12/Enchant/blob/master/wireframe/EnchantWComponents.pdf). 

# Enchant Component Hierarchy 

### General 
-----------
- Root 
  - App 
    - Navbar
    - MainPage (all other Components are rendered inside here) 

### Splash Page 
-----------
- Banner
- SessionFormContainer
  - SessionForm
    - State: `session`

### Index Page 
-----------
- Navigation Bar 
  - Components
    - NavBar Links 
    - Personal Nav Links 
- PortfolioIndexContainer + PortfolioIndex (main page area) 
    - PortfolioIndexItem (thumbnails) 
      - State: `portfolio[:id]`, `user[:portfolio_id]`,`user[:id]`,`ui`

### Portfolio Open Page 
-----------
- PortfolioViewContainer + PortfolioView
  - SideBarUserInfo
  - SidebarPortfolioInfo
    - State: `portfolio[:id, :category, :media, :user_id, :views, :likes, :published_date, :name]`, `user[:id, :name, :photo]`
- SideBarMiscLinks 


### Comments Form 
- CommentsIndexContainer
  - CommentsIndex
    - CommentsIndexItem


### Profile Page 
-----------
- ProfileContainer 
  - ProfileInfo
  - ProfileStats
  - ProfileText
- ProfileIndexContainer
  - ProfileIndex 
    - ProfileIndexItems (thumbnails) 
