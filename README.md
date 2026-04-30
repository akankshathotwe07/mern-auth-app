\documentclass[12pt]{article}

\usepackage[a4paper, margin=1in]{geometry}
\usepackage{titlesec}
\usepackage{enumitem}
\usepackage{xcolor}

\title{\textbf{MERN Authentication System}}
\author{Akanksha Thotwe}
\date{\30-4-26}

\begin{document}

\maketitle

\section*{Abstract}
This project presents a secure and scalable User Authentication System developed using the MERN stack (MongoDB, Express.js, React.js, Node.js). It implements modern authentication mechanisms including JWT-based authentication, password hashing, email verification, and password reset functionality.

\section*{Technologies Used}
\begin{itemize}[noitemsep]
    \item Frontend: React.js, HTML, CSS, JavaScript
    \item Backend: Node.js, Express.js
    \item Database: MongoDB (Mongoose)
    \item Authentication: JSON Web Token (JWT), bcrypt
    \item Email Service: Nodemailer with Brevo SMTP
\end{itemize}

\section*{Key Features}
\begin{itemize}
    \item Secure user registration and login system
    \item Password encryption using bcrypt
    \item JWT-based authentication for protected routes
    \item Email verification using Nodemailer and Brevo
    \item Forgot and reset password functionality via email
    \item Middleware-based route protection
\end{itemize}

\section*{System Architecture}
The application follows a client-server architecture:
\begin{itemize}
    \item React frontend handles user interaction
    \item Node.js and Express backend manage API requests
    \item MongoDB stores user data securely
\end{itemize}

\section*{Authentication Flow}
\begin{enumerate}
    \item User registers with email and password
    \item Password is hashed using bcrypt before storage
    \item Verification email is sent to the user
    \item User verifies account via email link
    \item JWT token is generated upon login
    \item Protected routes are accessed using the token
\end{enumerate}

\section*{Security Measures}
\begin{itemize}
    \item Password hashing with bcrypt
    \item Token-based authentication (JWT)
    \item Secure environment variables (.env)
    \item Email-based account verification
    \item Token expiration handling
\end{itemize}

\section*{Future Enhancements}
\begin{itemize}
    \item OAuth integration (Google login)
    \item Role-Based Access Control (RBAC)
    \item Refresh token implementation
    \item Admin dashboard
\end{itemize}

\section*{Conclusion}
This project demonstrates the implementation of secure authentication practices in modern web applications. It highlights the importance of data security, user validation, and scalable architecture in full-stack development.

\end{document}
