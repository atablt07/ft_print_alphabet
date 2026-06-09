NAME = ft_print_alphabet

CC = gcc
CFLAGS = -Wall -Wextra -Werror

SRC = src/main.c src/ft_print_alphabet.c src/ft_putchar.c

all: $(NAME)

$(NAME): $(SRC)
	$(CC) $(CFLAGS) $(SRC) -o $(NAME)

clean:
	rm -f $(NAME)

fclean: clean

re: fclean all

.PHONY: all clean fclean re
