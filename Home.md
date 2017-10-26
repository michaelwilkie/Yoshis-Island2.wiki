Welcome to the Yoshis-Island2 wiki!
(Wiki currently under construction)
# Introduction
Here you will find information about current development status, classes, files, and other things related to the project.
* Status
* Classes
* Header files

# Status
Current list of classes implemented:
+ entity
+ particle
+ ltexture
+ ltimer
+ player class (subclass of Entity)

Functionality to be implemented:
+ Enemy class

A generic enemy class that will have a collider that will act as a hurtbox for the player class
or just a generic hurtbox for any entity. Subclasses will vary.
Enemy AI will just be reflex based agents.
+ Tile class

Tile class will implement walls with textures that may or may not be animated.
+ Trigger class

Trigger class will be part of the logic of level design. More functionality like this will emerge throughout development.
+ Global Entity Vector

One way to simplify the game loop and make the code more easy to read. This will handle rendering, collision, and physics for any Entity instance which will be added when loading the level/game.
+ Class decoupling

There are a few design problems within the current code. For instance, the player used to have a frame counter that was defined in main instead of inside the player object. There are more things like this that I must address if the Global Entity Vector will work properly.
+ Fixing file dependencies

There are linking problems when giving classes their own header files to simplify the main header "MYSDL_FUNC.h"
In order to make the code more modular, this problem must be fixed.
+ Particle effects

A particle class is implemented but not currently used. It will eventually make its way in, but whether it be part of the entity class or the physics-handling functions will be determined later.
+ Parallax scrolling background effect

A cool effect that literally adds depth and immersion to the game. It looks tricky but it will be implemented as some sort of vector of layers of ltextures.

# Classes
## LTexture
Bridging SDL's C-written library to the C++ object oriented paradigm. This class hides pointers from us (for the most part) and makes it easier to load and render images to the screen.
`
public:

LTexture();

    Constructor.
~LTexture();

    Destructor.
SDL_Texture* getSDLTexture();

    Returns pointer to SDL_Texture struct.
bool loadFromRenderedText(std::string textureText, SDL_Color textColor);

    Create SDL_Texture from text in textureText with color textColor.
bool LTexture::loadFromFile(std::string filepath, int filterR, int filterG, int filterB);

    Loads file from filepath and applies filter (R,G,B) for transparent backgrounds.
void setColor(Uint8 red, Uint8 green, Uint8 blue);

    Modify color of the SDL_Texture.
void free();

    Deallocates the texture without destroying the object.
void render(int x, int y, SDL_Rect* clip = NULL, double angle = 0.0, SDL_Point* center = NULL, SDL_RendererFlip flip = SDL_FLIP_NONE);

    Render the object at (x,y) showing a piece of the image within SDL_Rect* clip (otherwise the entire image), with an angle "angle", with center "center", and tell renderer to flip or not.
void setBlendMode(SDL_BlendMode blending);

    Set blending mode.
void setAlpha(Uint8 alpha);

    Set alpha modulation.
int getWidth();
int getHeight();

    Get image dimensions.

private:

SDL_Texture* mTexture;

    The actual hardware texture
int mWidth;
int mHeight;

    Image dimensions.
`
## Entity
The generic entity class. This class represents any object on the screen that can move, collide, or otherwise physically interact with the player.
`
public:

int ENT_WIDTH;

    Width.
int ENT_HEIGHT;

    Height.
const float ENT_VEL = 5.0;

    Maximum velocity of the Entity.
Entity(int x, int y);

    Constructor with specified x and y.
Entity();
    Constructor
bool collideflag;

    Returns whether or not Entity is colliding with anything
More efficient than calling a function every time to check.

void handleEvent(SDL_Event& e);

    Input handler for the Entity class. It might seem useless here but it will be used for controlling other Entities remotely.

void move(SDL_Rect& wall);

    Moves Entity while taking into account a wall. "wall" will eventually be replaced by the Global Entity Array so that all entities will be taken into account.

void render(int camX, int camY, int frame);

    Renders the Entity with respect to the camera (camX, camY) and its current frame which should be a member of this class instead of a parameter to the function. This will be fixed later.

bool isMoving();

    Returns whether or not velocity of this value is greater than one (in any dimension)

float getPosX();
float getPosY();

    Position accessors

int currentFrame();
void nextFrame();
bool isAnimationFinished();

    These three are the set of functions to be implemented as part of the decoupling process to remove design stinks from the project.

VECTOR getVelocity();

    Returns vector of Entity's current velocity.

Circle& getCollider();

    Returns collision circle of the Entity. There will be more collision shapes later to make the Entity class as generic as possible.

LTexture gTexture;
int gTextureWidth;
int gTextureHeight;

    Graphical component of the Entity. gTexture is the class associated with the image handler, the other two variables are the image dimensions

private:

int direction;

    The direction the entity is facing,
int frame;

    The current frame of animation
bool animcomplete;

    True if frame has reached a certain value
int lastdirection;

    Gets last direction.
float mPosX, mPosY;

    Position variables.
float mVelX, mVelY;

    Velocity variables.
VECTOR velocity;

    Velocity vector, will use this implementation later.
VECTOR gravity;

    Gravity vector, will use this for gravity or otherwise cool effects.
SDL_Rect last;

    Last place collider was.
SDL_Rect mCollider;

    Collision rectangle of the Entity.
Circle cCollider;

    Collision circle of the Entity
void shiftColliders();

    Function that moves the collision shapes with respect to the Entity's origin.
`