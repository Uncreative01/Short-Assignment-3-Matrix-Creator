
# create_matrix -------------------------------

def create_matrix(n):
    """Creates an n x n matrix by asking the user for values row by row."""
    matrix = []
    total_values = n * n
    print(f"\nYou will need to enter {total_values} values.")

    # Loop over rows
    for i in range(n):
        row = []
        # Loop over columns
        for j in range(n):
            value = input(f"Enter value for position ({i+1},{j+1}): ")
            row.append(value)
        # Add row to matrix
        matrix.append(row)
    return matrix

# Display_matrix -------------------------------

def display_matrix(matrix):
    """Displays the matrix in a clean format."""
    print("\nHere is your matrix:")
    for row in matrix:
        print(" ".join(str(x) for x in row))


# Add_matrices -------------------------------

def add_matrices(A, B):
    """Adds two matrices of the same size."""
    n = len(A)
    return [[int(A[i][j]) + int(B[i][j]) for j in range(n)] for i in range(n)]

# Multiply_matrices ------------------------------

def multiply_matrices(A, B):
    """Multiplies two matrices of the same size."""
    n = len(A)
    result = [[0] * n for _ in range(n)]
    # Standard matrix multiplication algorithm
    for i in range(n):
        for j in range(n):
            for k in range(n):
                result[i][j] += int(A[i][k]) * int(B[k][j])
    return result

# Main Program -------------------------------

def main():
    # Ask user for matrix size
    n = int(input("Enter the size of the matrix (n): "))
    
    # Create first matrix
    matrix1 = create_matrix(n)
    display_matrix(matrix1)

    # Ask if user wants a second matrix
    choice = input("\nDo you want to create another matrix for addition or multiplication? (y/n): ")
    if choice.lower() == "y":
        print("\nCreating the second matrix...")
        matrix2 = create_matrix(n)
        display_matrix(matrix2)

        # Ask for operation type
        operation = input("\nWould you like to add or multiply the two matrices? (add/multiply): ")
        if operation == "add":
            result = add_matrices(matrix1, matrix2)
            print("\nResult of matrix addition:")
            display_matrix(result)
        elif operation == "multiply":
            result = multiply_matrices(matrix1, matrix2)
            print("\nResult of matrix multiplication:")
            display_matrix(result)
        else:
            print("Invalid choice. Exiting program.")

# Run the program -------------------------------

if __name__ == "__main__":
    main()
