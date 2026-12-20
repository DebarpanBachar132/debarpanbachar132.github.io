---
layout: about
title: About
permalink: /
subtitle: Undergraduate Student, Dept. of EEE, <a href="https://www.ruet.ac.bd/">RUET</a>

profile:
  align: right
  #image: prof_pic.jpg
  image_circular: false
  /*more_info: >
    <p>Dept. of EEE, RUET</p>
    <p>Rajshahi, Bangladesh</p>*/

selected_papers: false
social: true

announcements:
  enabled: true
  scrollable: true
  limit: 5
---
<div class="custom-profile">
  <img src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="Debarpan Bachar">
  <div class="profile-caption">
    Dept. of EEE, RUET<br>Rajshahi, Bangladesh
  </div>
</div>

Hi! I am an undergraduate student in the **Department of Electrical and Electronic Engineering (EEE)** at **Rajshahi University of Engineering & Technology (RUET)** (Session 2023–24, CGPA: 3.66/4.00). My research and technical interests lie in **machine learning, embedded systems, robotics, and electronics**.

Recently, I developed a domain-informed, interpretable hybrid stacking ensemble framework for **transformer fault diagnosis using dissolved gas analysis (DGA)**, achieving 89.80% accuracy on the IEC TC 10 reference dataset. Beyond research, I am actively involved in student leadership as the **Secretary of the IEEE RUET Robotics and Automation Society Student Branch Chapter** and have built practical embedded and web projects.

I completed my Higher Secondary Certificate (HSC) from **Notre Dame College, Dhaka** with a GPA of 5.00/5.00. You can find my CV [here](https://drive.google.com/file/d/1V7lTApS23t10SGadVgJLHGsyQCSs4VFN/view).
<style>
  /* পুরো পেজে হালকা ও প্রিমিয়াম বেজ-গ্রিন ও ক্রিম গ্রেডিয়েন্ট ব্যাকগ্রাউন্ড */
  body {
    font-family: 'Times New Roman', Times, serif;
    background: linear-gradient(135deg, #f7f4eb 0%, #e9f0e6 50%, #fdfaf0 100%) !important;
    background-attachment: fixed !important;
    color: #1f2922;
  }

  /* ডার্ক মোডের জন্য আলাদা গ্রেডিয়েন্ট */
  html[data-theme="dark"] body {
    background: linear-gradient(135deg, #121814 0%, #1a241d 50%, #141a16 100%) !important;
    color: #e8ece9;
  }

  /* উপরের মেনু বারে গ্লাসমরফিজম ইফেক্ট */
  .navbar {
    background: rgba(247, 244, 235, 0.72) !important;
    backdrop-filter: blur(12px) !important;
    -webkit-backdrop-filter: blur(12px) !important;
    border-bottom: 1px solid rgba(46, 107, 78, 0.15) !important;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.04);
  }
  html[data-theme="dark"] .navbar {
    background: rgba(18, 24, 20, 0.78) !important;
    border-bottom: 1px solid rgba(212, 175, 55, 0.2) !important;
  }

  /* পেজ লোড হওয়ার সময় স্মুথ ফেড-ইন অ্যানিমেশন */
  @keyframes fadeUp {
    from {
      opacity: 0;
      transform: translateY(18px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .post {
    animation: fadeUp 0.7s ease-out forwards;
  }

  /* মূল নাম ও টাইটেলে সুন্দর স্টাইল */
  .post-header .post-title {
    font-size: 2.8rem;
    font-weight: 700;
    letter-spacing: -0.02em;
    color: #1b4332;
    margin-bottom: 6px;
  }
  html[data-theme="dark"] .post-header .post-title {
    color: #e9c46a;
  }

  /* আপনার পরিচিতির লেখাগুলোকে গ্লাস কার্ডের ভেতরে রাখা */
  .clearfix {
    background: rgba(255, 255, 255, 0.55);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.7);
    border-radius: 20px;
    padding: 28px 30px;
    box-shadow: 0 10px 35px rgba(27, 67, 50, 0.07);
    margin-bottom: 35px;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }
  .clearfix:hover {
    transform: translateY(-3px);
    box-shadow: 0 16px 42px rgba(27, 67, 50, 0.11);
  }
  html[data-theme="dark"] .clearfix {
    background: rgba(26, 36, 29, 0.6);
    border: 1px solid rgba(255, 255, 255, 0.08);
  }

  /* প্রোফাইল ছবিতে ডাইনামিক ফ্লোটিং ও গ্লো ইফেক্ট */
  .profile img {
    border-radius: 18px !important;
    border: 3px solid rgba(255, 255, 255, 0.9);
    box-shadow: 0 14px 32px rgba(27, 67, 50, 0.18);
    transition: transform 0.4s cubic-bezier(0.25, 0.8, 0.25, 1), box-shadow 0.4s ease;
    filter: none !important;
    backdrop-filter: none !important;
    opacity: 1 !important;
  }
  .profile img:hover {
    transform: translateY(-6px) scale(1.03);
    box-shadow: 0 22px 45px rgba(27, 67, 50, 0.28);
  }

  /* News হেডিং বড় হাতের ও নিচে গোল্ডেন লাইন */
  h2, h2 a[href*="news"] {
    text-transform: capitalize;
    font-weight: 700;
    color: #1b4332 !important;
    position: relative;
    display: inline-block;
    margin-bottom: 18px;
  }
  html[data-theme="dark"] h2, html[data-theme="dark"] h2 a[href*="news"] {
    color: #e9c46a !important;
  }
  h2::after {
    content: "";
    display: block;
    width: 48px;
    height: 3px;
    background: linear-gradient(90deg, #2e6b4e, #d4a337);
    border-radius: 2px;
    margin-top: 6px;
  }

  /* প্রতিটি News আইটেমকে আলাদা আলাদা ডাইনামিক কার্ড বানানো */
  .news .table-responsive table {
    border-collapse: separate;
    border-spacing: 0 12px;
  }
  .news .table-responsive table tr {
    background: rgba(255, 255, 255, 0.65);
    backdrop-filter: blur(8px);
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.04);
    border-radius: 14px;
    transition: transform 0.25s ease, box-shadow 0.25s ease, background 0.25s ease;
  }
  .news .table-responsive table tr:hover {
    transform: translateX(6px) translateY(-2px);
    background: rgba(255, 255, 255, 0.92);
    box-shadow: 0 8px 24px rgba(46, 107, 78, 0.14);
  }
  html[data-theme="dark"] .news .table-responsive table tr {
    background: rgba(30, 42, 34, 0.65);
  }
  html[data-theme="dark"] .news .table-responsive table tr:hover {
    background: rgba(40, 56, 45, 0.9);
  }
  .news .table-responsive table td, .news .table-responsive table th {
    border: none !important;
    padding: 14px 16px !important;
  }

  /* নিচের সোশ্যাল আইকনগুলোতে হোভার জুম */
  .social .contact-icons a {
    display: inline-block;
    transition: transform 0.25s ease, color 0.25s ease;
  }
  .social .contact-icons a:hover {
    transform: translateY(-5px) scale(1.18);
    color: #d4a337 !important;
  }

  /* সব লিংকে স্মুথ কালার ট্রানজিশন */
  a {
    color: #2e6b4e;
    transition: color 0.2s ease;
  }
  a:hover {
    color: #b58900;
    text-decoration: none;
  }
  /* ডেস্কটপে ছবি ডানপাশে থাকবে */
  .custom-profile {
    float: right;
    width: 32%;
    min-width: 220px;
    margin: 0 0 18px 24px;
    text-align: center;
  }
  .custom-profile img {
    width: 100%;
    border-radius: 18px;
    border: 3px solid rgba(255, 255, 255, 0.9);
    box-shadow: 0 14px 32px rgba(27, 67, 50, 0.18);
  }
  .profile-caption {
    margin-top: 8px;
    font-size: 0.9rem;
    opacity: 0.85;
  }

  /* মোবাইলে ছবি উপরে মাঝখানে ও লেখা নিচে থাকবে */
  @media (max-width: 768px) {
    .custom-profile {
      float: none !important;
      width: 75% !important;
      max-width: 260px;
      margin: 0 auto 22px auto !important;
    }
    .clearfix {
      padding: 20px 18px !important;
    }
  }
</style>
