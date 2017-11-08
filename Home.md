Welcome to the Przychodnia-lekarska wiki!


\documentclass[a4paper]{article} \usepackage{polski} \usepackage[cp1250]{inputenc} \usepackage{url}

\title{\bf{Elektroniczna przychodnia lekarska (PHP, MYSQL)}} \author{{\em Paweł Wilczek }{\em Łukasz Szkaradek } {\em Łukasz Mamak}} \date{}

\begin{document}

\begin{titlepage} \maketitle \thispagestyle{empty} \bigskip \begin{center} Zespołowe przedsięwzięcie inżynierskie

Informatyka

Rok. akad. 2017/2018, sem. I

Prowadzący: dr hab. Marcin Mazur \end{center} \end{titlepage}

\tableofcontents \thispagestyle{empty}

\newpage

\section{Opis projektu}

\subsection{Członkowie zespołu}

\begin{enumerate} \item Łukasz Szkaradek (kierownik projektu). \item Paweł Wilczek. \item Łukasz Mamak. \end{enumerate}

\subsection{Cel projektu (produkt)}

Celem projektu jest stworzenie strony internetowej z zastosowaniem php i mysql, która ma na celu obsługę wirtualnej przychodni lekarskiej oraz zwiększenie jej wydajności.

\subsection{Potencjalny odbiorca produktu (klient)}

Klientem może być przychodnia lekarska chcąca usprawnić wydajność niskim kosztem.

\subsection{Metodyka}

Projekt będzie realizowany przy użyciu (zaadaptowanej do istniejących warunków) metodyki {\em Scrum}.

\section{Wymagania użytkownika} Przedstawić listę wymagań użytkownika w postaci ,,historyjek'' (User stories). Każda historyjka powinna opisywać jedną cechę systemu. Struktura: As a [type of user], I want [to perform some task] so that I can [achieve some goal/benefit/value] (zob. np. \cite{us}).>>

\subsection{User story 1}

Jako pacjent, chciałbym mieć możliwość zapisu do danego specjalisty za pośrednictwem strony internetowej przychodni, dzięki czemu nie musiałbym udać się tam osobiście i mógłbym przez to lepiej zarządzać czasem jaki mam do dyspozycji danego dnia.

\subsection{User story 2}

Jako pacjent chciałbym mieć wgląd do mojej karty pacjenta poprzez stronę przychodni tak abym mógł łatwo sprawdzić aktualną listę moich wizyt z lekarzem.

\subsection{User story 3}

Jako dyrektor placówki chciałbym posiadać konto admina by zarządzać elektroniczną przychodnią tak, aby w pełni czuwać nad moimi pracownikami.

\subsection{User story 4}

Jako lekarz chce żeby oprogramowanie przychodni miało łatwy i szybki dostęp do wszystkich moich aktualnych wizyt.


\subsection{User story 5}

Jako recepcjonista w przychodni chciałbym mieć dostęp do elektronicznej bazy przychodni co w przeciwieństwie do tradycyjnej formy skróciło by mój czas reakcji i zmniejszyło ilość mojej pracy.

\subsection{User story 6}

Jako pacjent chciałbym mieć dostęp do aktualności w przychodni takie jak opóźnienia w przyjmowaniu przez lekarzy, tak aby w takim przypadku inaczej zagospodarować czas.

\subsection{User story 7}

Jako dyrektor chciałbym, aby platforma internetowa zwiększyła wydajność naszej placówki poprzez łatwość w rejestracji i katalogowaniu danych.

\subsection{User story 8}

Jako lekarz chciałbym mieć dostęp do elektronicznej wersji karty pacjenta co umożliwiało by mi poznanie historii choroby pacjenta i jej edycje w razie konieczności.

\subsection*{<<Tutaj dodawać kolejne historyjki>>}

\section{Harmonogram}

\subsection{Rejestr zadań (Product Backlog)}

\begin{itemize} \item Data rozpoczęcia: 11.10.2017. \item Data zakończenia: 08.11.2017. \end{itemize}

\subsection{Sprint 1}

\begin{itemize} \item Data rozpoczęcia: 08.11.2017. \item Data zakończenia: 29.11.2017. \item Scrum Master: Łukasz Szkaradek. \item Product Owner: Łukasz Mamak. \item Development Team: Paweł Wilczek, Łukasz Szkaradek. \end{itemize}

\subsection{Sprint 2}

\begin{itemize} \item Data rozpoczęcia: 29.11.2017. \item Data zakończenia: 27.12.2017. \item Scrum Master: Łukasz Mamak. \item Product Owner: Paweł Wilczek. \item Development Team: Łukasz Szkaradek, Łukasz Mamak. \end{itemize}

\subsection{Sprint 3}

\begin{itemize} \item Data rozpoczęcia: 27.12.2017. \item Data zakończenia: 24.01.2018. \item Scrum Master: Paweł Wilczek. \item Product Owner: Łukasz Szkaradek. \item Development Team: Łukasz Mamak, Paweł Wilczek. \end{itemize}

\subsection*{<<Tutaj dodawać kolejne Sprint'y>>}

\section{Product Backlog}

\subsection{Backlog Item 1} \paragraph{Tytuł zadania.} Stworzenie początkowej bazy danych. \paragraph{Opis zadania.} Stworzenie niepełnej jeszcze bazy danych, która służyć będzie do testowania początkowych zadań. \paragraph{Priorytet.} <>. \paragraph{Definition of Done.} Napisanie w języku MYSQL bazę początkową, z powiązaniami, która będzie spełniała rolę w początkowej fazie projektu. W późniejszym czasie będzie ona ulepszana.


\subsection{Backlog Item 2} \paragraph{Tytuł zadania.} Tytułowa strona. \paragraph{Opis zadania.} Stworzenie strony głównej wyświetlanej po wejściu na stronę internetową. \paragraph{Priorytet.} <>. \paragraph{Definition of Done.} Napisanie w języku PHP strony początkowej, która zawierać będzie odnośniki do reszty pod stron. Strona ta jest również szablonem dla reszty podstron.


\subsection{Backlog Item 3} \paragraph{Tytuł zadania.} Formularz zapisu dla pacjentów. \paragraph{Opis zadania.} Stworzenie strony dzięki której będzie można zapisać się do listy pacjentów. \paragraph{Priorytet.} <>. \paragraph{Definition of Done.} Napisanie strony zawierającej formularz, która po otrzymaniu danych, tworzyć będzie wpis do bazy danych w którym zawarte będą wszystkie dane pacjenta.


\subsection{Backlog Item 4} \paragraph{Tytuł zadania.} Strona logowania pacjenta. \paragraph{Opis zadania.} Stworzenie strony, która będzie dawała możliwość logowania się jako pacjent i zapisywania do specjalistów. \paragraph{Priorytet.} <>. \paragraph{Definition of Done.} Napisanie strony, która po odpowiedniej weryfikacji z bazą danych, ukazywać będzie formularz zapisu do odpowiednich specjalistów.


\subsection{Backlog Item 5} \paragraph{Tytuł zadania.} Aktualności. \paragraph{Opis zadania.} Dodanie do strony głównej listę aktualności. \paragraph{Priorytet.} <>. \paragraph{Definition of Done.} Dodanie do bazy danych nową tablicę i edycja strony głównej tak aby wyświetlała w sposób przejrzysty zawartość nowej tablicy jak listę aktualności.


\subsection{Backlog Item 6} \paragraph{Tytuł zadania.} Aktualizacja bazy danych. \paragraph{Opis zadania.} Dodanie do bazy danych potrzebnych tablic i ewentualna edycja starych tablic w razie potrzeby. \paragraph{Priorytet.} <>. \paragraph{Definition of Done.} Dodanie do bazy danych, tablic wraz z połączeniami potrzebnych do obsługi logowania: dyrektora, recepcjonisty, recepcjonisty. Analiza wymagań i naniesienie zmian na bazę danych.


\subsection{Backlog Item 7} \paragraph{Tytuł zadania.} Strona logowania pracowników. \paragraph{Opis zadania.} Napisanie strony, która będzie dawać dostęp do logowania i wyświetlania listy opcji dla: dyrektora, recepcjonisty i lekarza. \paragraph{Priorytet.} <>. \paragraph{Definition of Done.} Stworzenie strony internetowej pozwalającej na logowanie się poprzez formularz: dyrektora, lekarza, recepcjonisty wraz z wyświetlaniem się odpowiednio dla każdego różnych opcji z odnośnikami.

\subsection{Backlog Item 8} \paragraph{Tytuł zadania.} Wyświetlanie, edycja, usuwanie. \paragraph{Opis zadania.} Stworzenie stron obsługujących edycję, wyświetlanie i usuwanie danych z tablic. \paragraph{Priorytet.} <>. \paragraph{Definition of Done.} Stworzenie grupy stron, które będą dawały władzę nad wyświetlaniem, edycją i usuwaniem odpowiednich krotek w bazie danych, wraz z zabezpieczeniami przed nieautoryzowanym dostępem. Strony te mają być dostępne w odnośnikach na stronie logowania przez pracowników.


\subsection*{<<Tutaj dodawać kolejne zadania>>}

\section{Sprint 1} \subsection{Cel} <<Określić, w jakim celu tworzony jest przyrost produktu>>. \subsection{Sprint Planning/Backlog}

\paragraph{Tytuł zadania.} <<Tytuł>>. \begin{itemize} \item Estymata: <<szacowana czasochłonność (w ,,koszulkach'')>>. \end{itemize}

\paragraph{Tytuł zadania.} <<Tytuł>>. \begin{itemize} \item Estymata: <<szacowana czasochłonność (w ,,koszulkach'')>>. \end{itemize}

\paragraph{<<Tutaj dodawać kolejne zadania>>}

\subsection{Realizacja}

\paragraph{Tytuł zadania.} <<Tytuł>>. \subparagraph{Wykonawca.} <>. \subparagraph{Realizacja.} <<Sprawozdanie z realizacji zadania (w tym ocena zgodności z estymatą). Kod programu (środowisko \texttt{verbatim}): \begin{verbatim} for (i=1; i<10; i++) ... \end{verbatim}>>.

\paragraph{Tytuł zadania.} <<Tytuł>>. \subparagraph{Wykonawca.} <>. \subparagraph{Realizacja.} <<Sprawozdanie z realizacji zadania (w tym ocena zgodności z estymatą). Kod programu (środowisko \texttt{verbatim}): \begin{verbatim} for (i=1; i<10; i++) ... \end{verbatim}>>.

\paragraph{<<Tutaj dodawać kolejne zadania>>}

\subsection{Sprint Review/Demo} <<Sprawozdanie z przeglądu Sprint'u -- czy założony cel (przyrost) został osiągnięty oraz czy wszystkie zaplanowane Backlog Item'y zostały zrealizowane? Demostracja przyrostu produktu>>.

\section{Sprint 2}

\subsection{Cel} <<Określić, w jakim celu tworzony jest przyrost produktu>>.

\subsection{Sprint Planning/Backlog}

\paragraph{Tytuł zadania.} Stworzenie początkowej bazy danych. \begin{itemize} \item Estymata: M. \end{itemize}
\paragraph{Tytuł zadania.} Tytułowa strona. \begin{itemize} \item Estymata: L. \end{itemize}
\paragraph{Tytuł zadania.} Formularz zapisu dla pacjentów. \begin{itemize} \item Estymata: M. \end{itemize}
\paragraph{Tytuł zadania.} Strona logowania pacjenta. \begin{itemize} \item Estymata: M. \end{itemize}
\paragraph{Tytuł zadania.} Aktualności. \begin{itemize} \item Estymata: S. \end{itemize}
\paragraph{Tytuł zadania.} Aktualizacja bazy danych. \begin{itemize} \item Estymata: XL. \end{itemize}
\paragraph{Tytuł zadania.} Strona logowania pracowników. \begin{itemize} \item Estymata: XL. \end{itemize}
\paragraph{Tytuł zadania.} Wyświetlanie, edycja, usuwanie. \begin{itemize} \item Estymata: XXL. \end{itemize}

\paragraph{<<Tutaj dodawać kolejne zadania>>}

\subsection{Realizacja}

\paragraph{Tytuł zadania.} <<Tytuł>>. \subparagraph{Wykonawca.} <>. \subparagraph{Realizacja.} <<Sprawozdanie z realizacji zadania (w tym ocena zgodności z estymatą). Kod programu (środowisko \texttt{verbatim}): \begin{verbatim} for (i=1; i<10; i++) ... \end{verbatim}>>.

\paragraph{Tytuł zadania.} <<Tytuł>>. \subparagraph{Wykonawca.} <>. \subparagraph{Realizacja.} <<Sprawozdanie z realizacji zadania (w tym ocena zgodności z estymatą). Kod programu (środowisko \texttt{verbatim}): \begin{verbatim} for (i=1; i<10; i++) ... \end{verbatim}>>.

\paragraph{<<Tutaj dodawać kolejne zadania>>}

\subsection{Sprint Review/Demo} <<Sprawozdanie z przeglądu Sprint'u -- czy założony cel (przyrost) został osiągnięty oraz czy wszystkie zaplanowane Backlog Item'y zostały zrealizowane? Demostracja przyrostu produktu>>.

\section*{<<Tutaj dodawać kolejne Sprint'y>>}

\begin{thebibliography}{9}

\bibitem{Cov} S. R. Covey, {\em 7 nawyków skutecznego działania}, Rebis, Poznań, 2007.

\bibitem{Oet} Tobias Oetiker i wsp., Nie za krótkie wprowadzenie do systemu \LaTeX \ $2_\varepsilon$, \url{ftp://ftp.gust.org.pl/TeX/info/lshort/polish/lshort2e.pdf}

\bibitem{SchSut} K. Schwaber, J. Sutherland, {\em Scrum Guide}, \url{http://www.scrumguides.org/}, 2016.

\bibitem{apr} \url{https://agilepainrelief.com/notesfromatooluser/tag/scrum-by-example}

\bibitem{us} \url{https://www.tutorialspoint.com/scrum/scrum_user_stories.htm}

\end{thebibliography}

\end{document}

% ----------------------------------------------------------------