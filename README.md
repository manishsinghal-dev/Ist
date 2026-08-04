import turtle
posts = [
    {
        "title": "Welcome to My Turtle Blog!",
        "author": "Admin",
        "content": "This entire blog system is rendered visually using Python's\nbuiltin Turtle graphics module. Pretty cool, right?",
    },
    {
        "title": "Why Python is Great",
        "author": "Coder",
        "content": "Python is simple, readable, and incredibly versatile.\nYou can build web apps, AI models, or turtle graphics!",
    },
]

current_page = 0

# Screen Setup
screen = turtle.Screen()
screen.setup(width=700, height=550)
screen.title("Python Turtle Visual Blog System")
screen.bgcolor("#f4f4f9")
screen.tracer(0)  # Turn off automatic animation for instant drawing

# Drawer Turtle (renders text and UI)
drawer = turtle.Turtle()
drawer.hideturtle()
drawer.penup()


def draw_button(x, y, width, height, color, label):
    drawer.goto(x, y)
    drawer.color(color)
    drawer.begin_fill()
    for _ in range(2):
        drawer.forward(width)
        drawer.left(90)
        drawer.forward(height)
        drawer.left(90)
    drawer.end_fill()

    # Label text
    drawer.goto(x + width / 2, y + (height / 4))
    drawer.color("white")
    drawer.write(label, align="center", font=("Arial", 11, "bold"))


def render_ui():
    drawer.clear()

    # Header
    drawer.goto(0, 210)
    drawer.color("#333333")
    drawer.write("MY TURTLE BLOG", align="center", font=("Arial", 22, "bold"))

    drawer.goto(0, 190)
    drawer.write(
        f"Post {current_page + 1} of {len(posts)}",
        align="center",
        font=("Arial", 11, "italic"),
    )

    # Post Card Box
    drawer.goto(-300, 170)
    drawer.color("#ffffff")
    drawer.begin_fill()
    for _ in range(2):
        drawer.forward(600)
        drawer.right(90)
        drawer.forward(240)
        drawer.right(90)
    drawer.end_fill()

    # Border for Post Card
    drawer.color("#cccccc")
    drawer.pendown()
    for _ in range(2):
        drawer.forward(600)
        drawer.right(90)
        drawer.forward(240)
        drawer.right(90)
    drawer.penup()

    # Display Post Content
    post = posts[current_page]

    drawer.goto(-280, 130)
    drawer.color("#222222")
    drawer.write(
        post["title"], align="left", font=("Arial", 16, "bold")
    )

    drawer.goto(-280, 105)
    drawer.color("#666666")
    drawer.write(
        f"By {post['author']}", align="left", font=("Arial", 10, "italic")
    )

    drawer.goto(-280, 60)
    drawer.color("#444444")
    drawer.write(post["content"], align="left", font=("Arial", 12, "normal"))

    # Navigation Buttons
    draw_button(-280, -130, 100, 40, "#007bff", "< Prev")
    draw_button(-160, -130, 100, 40, "#007bff", "Next >")
    draw_button(150, -130, 130, 40, "#28a745", "+ New Post")

    screen.update()


def handle_click(x, y):
    global current_page

    # Prev Button Click (-280 to -180, -130 to -90)
    if -280 <= x <= -180 and -130 <= y <= -90:
        if current_page > 0:
            current_page -= 1
            render_ui()

    # Next Button Click (-160 to -60, -130 to -90)
    elif -160 <= x <= -60 and -130 <= y <= -90:
        if current_page < len(posts) - 1:
            current_page += 1
            render_ui()

    # New Post Button Click (150 to 280, -130 to -90)
    elif 150 <= x <= 280 and -130 <= y <= -90:
        title = screen.textinput("New Blog Post", "Enter Post Title:")
        if title:
            author = (
                screen.textinput("New Blog Post", "Enter Author Name:")
                or "Anonymous"
            )
            content = (
                screen.textinput("New Blog Post", "Enter Content:") or ""
            )

            posts.append(
                {"title": title, "author": author, "content": content}
            )
            current_page = len(posts) - 1
            render_ui()


# Event listener
screen.onclick(handle_click)

# Initial Render
render_ui()
screen.mainloop()
