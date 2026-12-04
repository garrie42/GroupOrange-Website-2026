---
layout: page
title: Home
---

<div style="position: relative; padding: 60px 30px 50px 30px; border-radius:18px; box-shadow:0 4px 18px rgba(0,0,0,.08); margin-bottom: 24px; background-image: linear-gradient(rgba(15, 23, 42, 0.55), rgba(15, 23, 42, 0.65)), url('{{ '/assets/img/hero-bg.jpg' | relative_url }}'); background-size: cover; background-position: center; color: #ffffff; min-height: 380px;">

  <div style="text-align:center; max-width: 920px; margin: 0 auto;">
    <p style="margin:0 0 8px 0; font-size:.95rem; letter-spacing:.04em; color:#e2e8f0;">
      Team Orange · Old Dominion University · CS410 & CS411W
    </p>

    <h1 style="margin: 0 0 10px 0; font-size: 3.2rem; line-height:1.05; color:#ffffff;">PatientPath</h1>

    <p style="font-size: 1.4rem; margin: 0 0 14px 0; color:#f1f5f9;">
      <strong>"From Fax to Fast: Modernizing Medical Record Exchange"</strong>
    </p>

    <p style="max-width: 860px; margin: 0 auto 22px auto; font-size:1.05rem; line-height:1.6; color:#e2e8f0;">
      PatientPath is a secure digital platform designed to replace outdated fax-based medical record exchange with faster,
      more reliable, and more transparent sharing between healthcare providers. By improving the movement of referrals,
      records, and patient information, PatientPath aims to reduce delays, lower administrative burden, and support better
      coordinated care.
    </p>

    <div style="display:flex; flex-wrap:wrap; justify-content:center; gap:12px; margin-top: 10px;">
      <a href="{{ '/solution.html' | relative_url }}" style="display:inline-block; text-decoration:none; border:1px solid #14b8a6; background:#14b8a6; color:#ffffff; padding:11px 18px; border-radius:999px; font-weight:600;">Explore the Solution</a>
      <a href="{{ '/presentation.html' | relative_url }}" style="display:inline-block; text-decoration:none; border:1px solid rgba(255,255,255,.6); background:rgba(255,255,255,.1); color:#ffffff; padding:11px 18px; border-radius:999px; font-weight:600; backdrop-filter: blur(4px);">View Presentation</a>
      <a href="{{ '/deliverables.html' | relative_url }}" style="display:inline-block; text-decoration:none; border:1px solid rgba(255,255,255,.6); background:rgba(255,255,255,.1); color:#ffffff; padding:11px 18px; border-radius:999px; font-weight:600; backdrop-filter: blur(4px);">See Deliverables</a>
    </div>
  </div>

</div>

## Project Overview

Healthcare organizations still struggle with fragmented communication, delayed referrals, and inefficient record exchange.
PatientPath addresses these challenges through a secure, web-based system that enables providers to share records digitally,
track transfer status, and support interoperability across different healthcare environments.

Rather than functioning as a full electronic health record system, PatientPath focuses on one critical gap:
**secure, efficient cross-organization exchange of patient information**.

<div style="margin-top: 18px; display:grid; grid-template-columns:repeat(auto-fit, minmax(240px, 1fr)); gap:16px;">

  <div style="border:1px solid #dbe7f3; border-radius:14px; padding:16px; background:#f8fbff; box-shadow:0 1px 2px rgba(0,0,0,.04);">
    <h3 style="margin-top:0;">Problem</h3>
    <p>Fax-based workflows remain slow, error-prone, and difficult to track across healthcare organizations.</p>
    <p><a href="{{ '/problem.html' | relative_url }}"><strong>Explore the Problem →</strong></a></p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:14px; padding:16px; background:#f8fbff; box-shadow:0 1px 2px rgba(0,0,0,.04);">
    <h3 style="margin-top:0;">Solution</h3>
    <p>PatientPath provides secure digital sharing, referral support, and interoperability-focused design.</p>
    <p><a href="{{ '/solution.html' | relative_url }}"><strong>Explore the Solution →</strong></a></p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:14px; padding:16px; background:#f8fbff; box-shadow:0 1px 2px rgba(0,0,0,.04);">
    <h3 style="margin-top:0;">Key Features</h3>
    <p>Encryption, audit trails, role-based access, interoperability support, and workflow visibility.</p>
    <p><a href="{{ '/key-features.html' | relative_url }}"><strong>View Key Features →</strong></a></p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:14px; padding:16px; background:#f8fbff; box-shadow:0 1px 2px rgba(0,0,0,.04);">
    <h3 style="margin-top:0;">Presentations</h3>
    <p>Review the elevator pitch and feasibility presentation materials.</p>
    <p><a href="{{ '/presentation.html' | relative_url }}"><strong>View Presentations →</strong></a></p>
  </div>

</div>

---

## Problem Statement

Medical record transfer methods are often inefficient, disconnected, and dependent on outdated communication tools.
When providers rely on fax-based systems, records may be delayed, incomplete, unreadable, or lost entirely.
These breakdowns can slow referrals, postpone treatment, increase duplicate testing, and create frustration for both
providers and patients.

PatientPath is built around the idea that patients should not be forced to carry the burden of fragmented healthcare communication.

<p><a href="{{ '/problem.html' | relative_url }}"><strong>Read the Full Problem Analysis →</strong></a></p>

---

## Problem Characteristics

<div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(240px, 1fr)); gap:16px;">

  <div style="border:1px solid #e5e7eb; border-radius:12px; padding:16px; background:#ffffff;">
    <h3 style="margin-top:0;">Inefficient Transfers</h3>
    <p>Records can be delayed, misplaced, or transmitted with missing or illegible pages.</p>
  </div>

  <div style="border:1px solid #e5e7eb; border-radius:12px; padding:16px; background:#ffffff;">
    <h3 style="margin-top:0;">Disconnected Systems</h3>
    <p>Healthcare systems often lack seamless interoperability across providers and organizations.</p>
  </div>

  <div style="border:1px solid #e5e7eb; border-radius:12px; padding:16px; background:#ffffff;">
    <h3 style="margin-top:0;">Privacy & Security Risk</h3>
    <p>Outdated workflows can expose sensitive patient information to avoidable security and compliance risks.</p>
  </div>

  <div style="border:1px solid #e5e7eb; border-radius:12px; padding:16px; background:#ffffff;">
    <h3 style="margin-top:0;">Poor Scalability</h3>
    <p>Legacy communication methods do not scale well across large networks or growing organizations.</p>
  </div>

  <div style="border:1px solid #e5e7eb; border-radius:12px; padding:16px; background:#ffffff;">
    <h3 style="margin-top:0;">Usability Issues</h3>
    <p>Cluttered workflows and manual handoffs create friction for staff already working under time pressure.</p>
  </div>

  <div style="border:1px solid #e5e7eb; border-radius:12px; padding:16px; background:#ffffff;">
    <h3 style="margin-top:0;">Connectivity Constraints</h3>
    <p>Some environments, especially rural or under-resourced facilities, need resilience during limited connectivity.</p>
  </div>

</div>

---

## Solution Statement

PatientPath is a secure, centralized digital platform that enables healthcare providers to upload, access, manage,
and share patient records without relying on fax machines. It is designed to act as a bridge between organizations,
supporting efficient communication while improving visibility, accountability, and security throughout the transfer process.

The platform emphasizes practical healthcare workflow improvement rather than replacing every existing system.
Its purpose is to modernize one of the most persistent pain points in healthcare communication: moving patient information quickly and safely.

<p><a href="{{ '/solution.html' | relative_url }}"><strong>Read the Full Solution Overview →</strong></a></p>

---

## Solution Characteristics

<div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(260px, 1fr)); gap:16px;">

  <div style="border:1px solid #dbe7f3; border-radius:12px; padding:16px; background:#f8fbff;">
    <h3 style="margin-top:0;">Security & Compliance</h3>
    <p>End-to-end encryption, role-based access control, multi-factor authentication, and audit logging support a HIPAA-aligned architecture.</p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:12px; padding:16px; background:#f8fbff;">
    <h3 style="margin-top:0;">Interoperability</h3>
    <p>FHIR/HL7 compatibility and an API-first approach support communication across different healthcare systems.</p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:12px; padding:16px; background:#f8fbff;">
    <h3 style="margin-top:0;">Workflow Visibility</h3>
    <p>Digital tracking and clearer handoffs help reduce uncertainty in referrals and record delivery.</p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:12px; padding:16px; background:#f8fbff;">
    <h3 style="margin-top:0;">Scalability</h3>
    <p>Cloud-ready architecture supports growth across hospitals, clinics, and private practices.</p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:12px; padding:16px; background:#f8fbff;">
    <h3 style="margin-top:0;">Reliability</h3>
    <p>PatientPath is designed to reduce dependence on fragile manual communication processes.</p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:12px; padding:16px; background:#f8fbff;">
    <h3 style="margin-top:0;">Patient-Centered Design</h3>
    <p>The system supports faster, more coordinated care by helping the right information reach the right provider at the right time.</p>
  </div>

</div>

---

## Customers, End-Users, and Stakeholders

<div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(240px, 1fr)); gap:16px;">

  <div style="border:1px solid #e5e7eb; border-radius:12px; padding:16px; background:#ffffff;">
    <h3 style="margin-top:0;">Customers</h3>
    <p>Hospitals, private practices, specialty clinics, and healthcare networks seeking a better way to exchange patient records.</p>
  </div>

  <div style="border:1px solid #e5e7eb; border-radius:12px; padding:16px; background:#ffffff;">
    <h3 style="margin-top:0;">End-Users</h3>
    <p>Providers, office staff, referral coordinators, administrators, and patients interacting with transferred medical information.</p>
  </div>

  <div style="border:1px solid #e5e7eb; border-radius:12px; padding:16px; background:#ffffff;">
    <h3 style="margin-top:0;">Stakeholders</h3>
    <p>Healthcare organizations, compliance teams, IT staff, clinical staff, and patients who depend on secure and timely access to records.</p>
  </div>

</div>

---

## Explore the Project

<div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(220px, 1fr)); gap:16px;">

  <div style="border:1px solid #dbe7f3; border-radius:12px; padding:16px; background:#f8fbff; box-shadow:0 1px 2px rgba(0,0,0,.04);">
    <h3 style="margin-top:0;">Team</h3>
    <p>Meet the Group Orange team and view member roles and bios.</p>
    <p><a href="{{ '/team.html' | relative_url }}"><strong>Go to Team →</strong></a></p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:12px; padding:16px; background:#f8fbff; box-shadow:0 1px 2px rgba(0,0,0,.04);">
    <h3 style="margin-top:0;">Market</h3>
    <p>Review the market context, customer space, and industry relevance.</p>
    <p><a href="{{ '/market.html' | relative_url }}"><strong>Go to Market →</strong></a></p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:12px; padding:16px; background:#f8fbff; box-shadow:0 1px 2px rgba(0,0,0,.04);">
    <h3 style="margin-top:0;">Competitive Landscape</h3>
    <p>Compare PatientPath with current alternatives and competing approaches.</p>
    <p><a href="{{ '/competitive-landscape.html' | relative_url }}"><strong>Go to Competitive Landscape →</strong></a></p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:12px; padding:16px; background:#f8fbff; box-shadow:0 1px 2px rgba(0,0,0,.04);">
    <h3 style="margin-top:0;">Challenges & Mitigation</h3>
    <p>See project risks, constraints, and mitigation strategies.</p>
    <p><a href="{{ '/challenges-mitigation.html' | relative_url }}"><strong>Go to Challenges & Mitigation →</strong></a></p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:12px; padding:16px; background:#f8fbff; box-shadow:0 1px 2px rgba(0,0,0,.04);">
    <h3 style="margin-top:0;">References</h3>
    <p>Review cited sources and supporting project references.</p>
    <p><a href="{{ '/references.html' | relative_url }}"><strong>Go to References →</strong></a></p>
  </div>

  <div style="border:1px solid #dbe7f3; border-radius:12px; padding:16px; background:#f8fbff; box-shadow:0 1px 2px rgba(0,0,0,.04);">
    <h3 style="margin-top:0;">Glossary</h3>
    <p>Find definitions for project terminology, acronyms, and technical language.</p>
    <p><a href="{{ '/glossary.html' | relative_url }}"><strong>Go to Glossary →</strong></a></p>
  </div>

</div>

---

## External Links

For more information about the university and the computer science program associated with this project:

- [Old Dominion University](https://www.odu.edu)
- [ODU Computer Science Department](https://www.cs.odu.edu)

---

## Project Vision

PatientPath reflects a simple but important idea: patient information should move with the same urgency as patient care.
By replacing slow, manual communication with secure digital exchange, PatientPath aims to make healthcare coordination more
efficient, more reliable, and more patient-centered.
