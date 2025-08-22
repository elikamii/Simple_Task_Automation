import os
import shutil

def organize_files(directory):
    """Organizes files in a directory into subfolders based on file type."""
    if not os.path.isdir(directory):
        print(f"Error: Directory '{directory}' not found.")
        return

    file_types = {
        'Images': ['.jpg', '.jpeg', '.png', '.gif', '.bmp'],
        'Documents': ['.pdf', '.doc', '.docx', '.txt', '.xlsx', '.pptx'],
        'Videos': ['.mp4', '.mov', '.avi', '.mkv'],
        'Audio': ['.mp3', '.wav', '.aac'],
        'Archives': ['.zip', '.rar', '.tar', '.gz'],
        'Others': []
    }

    for filename in os.listdir(directory):
        if os.path.isfile(os.path.join(directory, filename)):
            file_extension = os.path.splitext(filename)[1].lower()
            moved = False
            for folder, extensions in file_types.items():
                if file_extension in extensions:
                    destination_folder = os.path.join(directory, folder)
                    if not os.path.exists(destination_folder):
                        os.makedirs(destination_folder)
                    shutil.move(os.path.join(directory, filename), destination_folder)
                    print(f"Moved '{filename}' to '{folder}'.")
                    moved = True
                    break
            if not moved:
                other_folder = os.path.join(directory, 'Others')
                if not os.path.exists(other_folder):
                    os.makedirs(other_folder)
                shutil.move(os.path.join(directory, filename), other_folder)
                print(f"Moved '{filename}' to 'Others'.")

if __name__ == "__main__":
    target_directory = input("Enter the path of the directory to organize: ")
    organize_files(target_directory)
