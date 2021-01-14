<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">

        <link rel="stylesheet" href="css/freestyle.css">
        <link rel="preconnect" href="https://fonts.gstatic.com">
        <link href="https://fonts.googleapis.com/css2?family=Pacifico&display=swap" rel="stylesheet">

        <!-- =====BOX ICONS===== -->
        <link href='https://cdn.jsdelivr.net/npm/boxicons@2.0.5/css/boxicons.min.css' rel='stylesheet'>

        <title>Yusuffront | Portofolio</title>
    </head>
    <body>
        <!--===== HEADER =====-->
        <header class="l-header">
            <nav class="nav bd-grid">
                <div>
                    <a href="#" class="nav__logo">Yusuf</a>
                </div>

                <div class="nav__menu" id="nav-menu">
                    <ul class="nav__list">
                        <li class="nav__item"><a href="#home" class="nav__link active"><i class='bx bx-home' ></i>  Home</a></li>

                        <li class="nav__item"><a href="#about" class="nav__link"><i class='bx bx-book'></i> About</a></li>

                        <li class="nav__item"><a href="#skills" class="nav__link"> <i class='bx bxl-dev-to'></i> Skills</a></li>

                        <li class="nav__item"><a href="#project" class="nav__link"><i class='bx bx-archive'></i>   Project</a></li>

                        <li class="nav__item"><a href="#contact" class="nav__link"><i class='bx bxs-contact'></i>   Contact</a></li>

                        <div class="nav__subtitle">
                            Muhammad Yusuf
                        </div>
        
                    </ul>
                </div>

                <div class="nav__toggle" id="nav-toggle">
                    <i class='bx bx-menu'></i>
                </div>
            </nav>
        </header>

        <main class="l-main">
            <!--===== HOME =====-->
            <section class="home bd-grid" id="home">
                <div class="home__data">

                    <h1 class="home__title">Let's<br><span class="home__title-color">Code</span><br> Web Designer</h1>

                    <a href="new_page.html" class="button" target="_blank">Next Page <i class='bx bxs-door-open'></i></a>
                   
                </div>

                <div class="home__img">    
                    <img src="images/image.png" alt="">
                </div>
            </section>

            <!--===== ABOUT =====-->
            <section class="about section " id="about">
                <h2 class="section-title"><i class='bx bx-book'></i>    About</h2>

                <div class="about__container bd-grid">
                    <div class="about__img">
                        <img src="images/image.png" alt="">
                    </div>
                    
                    <div class="about__title">
                        <h1 class="about__subtitle"><u>About Me</u></h1>
                        <p class="about__text"><em>
                        Assalamua'alaikum <br><br>
                        Perkenalkan nama saya <b>Muhammad Yusuf</b><br>
                       kuliah di Universitas Islam Kalimantan - Banjarmasin <br> 
                       Fakultas Teknik Informasi, Jurusan Teknik Informatika</em></p>
                    </div>
                </div>
            </section>

            <!--===== SKILLS =====-->
            <section class="skills section" id="skills">
                <h2 class="section-title"><i class='bx bxl-dev-to'></i> Skills</h2>
                    <div class="skill__title">
                        <h2 class="skills__subtitle">Beginner Skills</h2>
                        <p class="skills__text"> Saya adalah seorang pemula yang terjun ke dunia Website. Projek Portofolio saya ini adalah gambaran dari skill yang saya miliki. Tentu masih banyak kekurangan dalam website ini. Tapi kekurangan ini adalah motivasi saya untuk terus belajar dari mereka yang sudah lama berkecimpung di dunia web.</p>
                        <p class="skill_text_second"><em><strong>
                            " Semut menganggap dialah yang paling besar di rumahnya, tapi setelah ia keluar dari rumah. Ternyata langit adalah rumah terbesar"
                        </strong></em></p>
                    </div>
                <div class="skills__container bd-grid">          
                    <div>
                        <div class="skills__data">
                            <div class="skills__names">
                                <i class='bx bxl-html5 skills__icon'></i>
                                <span class="skills__name">HTML5</span>
                            </div>
                            <div class="skills__bar skills__html">

                            </div>
                            <div>
                                <span class="skills__percentage">25%</span>
                            </div>
                        </div>
                        <div class="skills__data">
                            <div class="skills__names">
                                <i class='bx bxl-css3 skills__icon'></i>
                                <span class="skills__name">CSS3</span>
                            </div>
                            <div class="skills__bar skills__css">
                                
                            </div>
                            <div>
                                <span class="skills__percentage">22%</span>
                            </div>
                        </div>
                        <div class="skills__data">
                            <div class="skills__names">
                                <i class='bx bxl-javascript skills__icon' ></i>
                                <span class="skills__name">JAVASCRIPT</span>
                            </div>
                            <div class="skills__bar skills__js">
                                
                            </div>
                            <div>
                                <span class="skills__percentage">17%</span>
                            </div>
                        </div>
                        <div class="skills__data">
                            <div class="skills__names">
                                <i class='bx bxs-paint skills__icon'></i>
                                <span class="skills__name">UX/UI</span>
                            </div>
                            <div class="skills__bar skills__ux">
                                
                            </div>
                            <div>
                                <span class="skills__percentage">15%</span>
                            </div>
                        </div>
                    </div>
                    
                    <div>              
                        <img src="images/project.jpg" alt="" class="skills__img">
                    </div>
                </div>
            </section>

            <!--===== PROJECT =====-->
            <section class="project section" id="project">
                <h2 class="section-title"><i class='bx bx-archive'></i> Project</h2>

                <div class="project__container bd-grid">
                    <div class="project__img">
                        <img src="images/p1.png" alt="">
                    </div>
                    <div class="project__img">
                        <img src="images/p2.png" alt="">
                    </div>
                    <div class="project__img">
                        <img src="images/p3.png" alt="">
                    </div>
                </div>
            </section>

            <!--===== CONTACT =====-->
            <section class="contact section" id="contact">
                <h2 class="section-title"><i class='bx bxs-contact'></i> Contact</h2>
                
                <div class="contact__container bd-grid">
                    <form action="" class="contact__form">
                        <input type="text" placeholder="Name" class="contact__input">
                        <input type="mail" placeholder="Email" class="contact__input">
                        <textarea name="" id="" cols="0" rows="7" class="contact__input"></textarea>
                        <input type="button" value="Send" class="contact__button button">
                    </form>
                </div>
            </section>
        </main>

        <!--===== FOOTER =====-->
        <footer class="footer">
            <p class="footer__title">Muhammad Yusuf</p>
            <div class="footer__social">
                <a href="https://t.me/@yusuffront" class="footer__icon"><i class='bx bxl-telegram'></i></i></a>
                <a href="mailto:yusuffront@gmail.com" class="footer__icon"><i class='bx bx-mail-send'></i></a>
                <a href="https://api.whatsapp.com/send/?phone=6282252245056&text=Saya+tertarik+dengan+website+Anda_absent=0" class="footer__icon"><i class='bx bxl-whatsapp'></i></a>
            </div>
            <p>&#169; 2021 copyright all right reserved</p>
        </footer>


        <!--===== SCROLL REVEAL =====-->
        <script src="https://unpkg.com/scrollreveal"></script>

        <!--===== MAIN JS =====-->
        <script src="js/main.js"></script>
    </body>
</html>
