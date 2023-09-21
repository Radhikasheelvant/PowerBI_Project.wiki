Que - Create flask app to allow download of a file similar to the upload file app we created in the class.

Ans - 

from flask import Flask, send_file

app = Flask(__name__)

# Route to serve the file

@app.route('/')

def download_file():
    
    # Path to the file you want to serve for download
    
    file_path = 'C:\\Users\\Radhika\\Desktop\\Eduonix\\Radhika_Sheelvant_DME_Resume1.pdf'  # Change this to the actual file path

    # Define the name that will be used for the downloaded file
    
    file_name = 'downloaded_file.txt'  # Change this to the desired file name

    # Send the file for download
   
    return send_file(file_path, as_attachment=True, attachment_filename=file_name)

if __name__ == '__main__':
    app.run(debug=True)