[[_TOC_]]

# 0 Introduction

The Protogen **protocol generator** is a software application that offers a variety of functions to simplify the protocol creation process. These instructions provide step-by-step instructions for using and setting up the software.

# 1 Guest

This section is for users who want to **view the protocols**.

## 1.1 Protocol Overview

![image](uploads/798bcad820d33f8a14203ef61e09f427/image.png)

The protocol overview is designed to **display protocols**. It indicates the **type of protocol** and the **topics** discussed in each session. By clicking on the **grid panel**, you can access the respective protocol.

## 1.2 Protocol View

In the **protocol view**, an **attendance list** and the **corresponding protocol** are displayed.

![image](uploads/a00c2967f59b52c90a5cbcc0ee5e0aac/image.png)

- **Type of protocol** (1)
- **Timeframe** during which the protocol was drafted. (2)
- **Attendees** in the **respective session** along with **their roles**. (3)
- Displays the **written protocol**. (4)
- Below the `Download as PDF` button, there is an option to **download the protocol** along with the **attendance list** in PDF format. (5)
- Ability to **navigate between** the `previous` and `next` **protocols**. (6)

## 1.3 Join Protocol

![image](uploads/2a9d839d11c6dce3d2e81c73c2219587/image.png)

There is an option to **join the protocol** by scanning the QR code.

1. **Scan** the QR-Code.
2. If you are logged in, your name will be **transferred automatically**.
3. Otherwise you can enter your name as in the picture above and press `Beitreten`.

You can also call up the "Beitreten" area via the navigation bar to access the protocol.

![image](uploads/cad98778ef73a94910d49a2bbc731a2e/image.png)

# 2 Recorder

This section is relevant for the **recorder**. It explains the functionality of the **attendance list** and the **Markdown editor** used for composing the protocol. To use Markdown effectively, it is **recommended** to familiarize yourself with the following Markdown guide: Markdown Guide Cheat Sheet.

## 2.1 Attendance List

To manually add a new attendee:

1. Click on the `+` symbol under "Ausstehend".
2. Enter the **full name of the attendee** in the text field.
3. Confirm with the :white_check_mark: symbol in the textbox or by pressing the `[ENTER]` key.
4. Subsequently, use the drag-and-drop function to **move the attendee** into the **respective role**.

> :information_source:️ **Information:** Section 3.1.6.3 of the administration explains how the roles in the attendance list can be customized.

## 2.2 Create Protocol

To create a **new protocol**:

![image](uploads/558b6c2121796ca4b9781661c91205a8/image.png)

1. Select the correct **protocol type** (1).
2. Under point (2), the recorder can **manually add** the attendees and assign them to their roles.
3. Under point (3), the visitors to the meeting can **enter themselves as present**.
4. The **protocol is written** on the left side (5) and displayed in Markdown on the right side (6).
5. Under point (4) in the illustration there is a **toolbar** with which you can insert **Markdown components** into the protocol.
6. Under point (7) in the illustration, you can **adjust the size** of the editor as required.
7. To **save the protocol**, click on the `Fertigstellen` button.

# 3 Administration

This section is intended for the administrators of the protocol generator.

## 3.1 Admin Panel

The admin panel allows to manage various settings, such as the displayed logo, the protocol templates, the recipients of the protocols via e-mail, management of the roles, the area for legal matters, the content of the footer and the categories in the attendance list.

### 3.1.1 Edit Logo

![image](uploads/0e2a9a4a79fa33d28748dff1bf24164b/image.png)

1. Click on **Wähle eine Datei** (1).
2. A window will then open in which you can **select a .png file** of your choice. Select the **file** and **click on the `Open` button**.
3. To upload the logo, click on the `Hochladen` button (2).

### 3.1.2 Protocol Template

This section covers the creation and editing of protocol templates.

![image](uploads/b6ed0fbe8fcc0bcc6948e19f75d8f760/image.png)

#### 3.1.2.1 Create Template

To create a new protocol template:

1. Press the `+` symbol (3).
2. Enter the **name for your template**.
3. **Confirm** with the :white_check_mark: symbol in the textbox or by pressing the `[ENTER]` key.
4. Click on **your template** in the protocol template list (2) to **select** it.
5. Fill it out using Markdown in the **left window** (4).
6. Press the `Speichern` button (6) to **save the template**.

#### 3.1.2.2 Update Template

To update a protocol template:

1. Click on **the template** (2) you want to **edit**.
2. **Edit the content** of the template in the **left window** (4).
3. Press the `Speichern` button (6) to **save the template**.

### 3.1.3 E-Mail Receiver

In the E-Mail section, you can edit the E-Mail list and the content of the E-Mail sent to recipients after a new protocol is created.

![image](uploads/3cfdfd3deae6406b571553b897da9bc5/image.png)

> :warning: **Important:** To enable this feature, you must place a :white_check_mark: under (3).

#### 3.1.3.1 E-Mail List

To add a new recipient:

1. Click on the `+` symbol under "E-Mail Liste".
2. Enter the full e-mail of the receiver in the text field.
3. Confirm with the :white_check_mark: symbol in the textbox or by pressing the `[ENTER]` key.
4. Press the `Speichern` button (7) to **save the changes**.

#### 3.1.3.2 E-Mail Subject and Body

To change the email subject and body:

1. Customize your subject (4) using the variables.
2. Customize the content (5) using the variables.
3. Press the `Speichern` button (7) to **save the changes**.

#### 3.1.3.3 List of Available Variables

```
type - Protocol type
date - Date when the protocol was written
begin - Opening time
end - End time
link - Link to view
content - Content
attendees - Attendance list

Usage:
{{ variable }}
```

### 3.1.4 Permission Management

![image](uploads/c8ba5c8ff7dcf643e4c7f23b23ed8c9d/image.png)

In the Permissions section, you can designate administrators and recorders. Administrators have full access to the Admin Panel, while recordershave the ability to write protocols using their accounts.

To designate new administrators or recorders:

1. In the first section (1), all users who have **already registered** on the site are **displayed**.
2. In the second section (2) you can **search for users**. This works with both the **user ID and the name**.
3. Under "Details" on the right-hand side, it is possible to **grant the user administration rights** under point (3) and **recorder rights** under point (4) by pressing on the :white_check_mark: checkmark.

> :warning: **Important:** No further action is required. When the checkbox is activated, the rights are updated immediately.

### 3.1.5 Legal

In the "Legal" tab, there is the option to customize the content for the imprint (impressum) and privacy policy. The subpages are also compatible with Markdown.

![image](uploads/a5c8fe7d1d28fd74d83cc9f46bd4521f/image.png)

To customize the **imprint** and **privacy policy**:

1. Edit the **imprint** and **privacy policy** in the left windows (1) (3) respectively.
2. The texts **will be displayed** in Markdown in the right windows (2).
3. Press the `Speichern` button to update the imprint and privacy policy.

### 3.1.6 Additional Settings

![image](uploads/01d890e0512f66a309a8dc1f9c6afb7e/image.png)

#### 3.1.6.1 Download All Protocols as JSON

To **download the protocols**, simply press the `Download` button. You will receive a **protocols.json file**.

#### 3.1.6.2 Footer Content

In the Footer Content, you can enter the name of the website (2), which will then be displayed on the left side of the footer (2).

Furthermore, you can link your social media channels.

1. Enter the **links to your social media channels** in the designated fields.
2. The social media channels will be displayed as icons in the bottom right of the footer (3).
3. Under point (4), you can enter a link to the online meeting room of your choice.
4. Press the `Speichern` button (7) to **save the social media settings**.

#### 3.1.6.3 Categories in the Attendance List

1. Click on the `+` symbol (6).
2. Enter the **full name** of the **role** in the text field.
3. Confirm with the :white_check_mark: symbol in the textbox or by pressing the `[ENTER]` key.
4. Subsequently, use the drag-and-drop function to **move the order of roles**.
5. Press the `Speichern` button (8) to **save the attendance list**.