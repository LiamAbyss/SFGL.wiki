First things first, you'll have to create an SFML project :
- [Download SFML](https://www.sfml-dev.org/download.php)
- [SFML Tutorials](https://www.sfml-dev.org/tutorials/2.5/)

After you're done with setting your project up, download or clone this project and add the source code where you want in your project.
Don't forget to add the files in your project.
SFGL must be compiled with the norm C++17.
In Visual Studio, you may have to set the character set of your project to MBCS (Multibyte character set).

Here is the SFML Get Started example made with SFGL :
```cpp
#include "SFGL/Game.h"

class MainScene : public sfg::Scene
{
	sf::CircleShape shape;

	// Inherited from Scene
	void initialize() override
	{
		shape.setRadius(100.F);
		shape.setFillColor(sf::Color::Green);
	}

	void update(sf::Time dt, sf::Event& ev) override
	{
		// No logic needed
	}
	void update(sf::Time dt) override
	{
		// No logic needed
	}

	void render() override
	{
		window().draw(shape);
	}
};

int main()
{
	sfg::Game game("SFGL - Get Started", sf::VideoMode(200, 200), sf::Style::Default);
	game.addScene("MainScene", new MainScene());
	game.setCurrentScene("MainScene");
	game.launch();
}
```

Of course if your project has many scenes, or a large one, you most likely want to create it in a separated file.