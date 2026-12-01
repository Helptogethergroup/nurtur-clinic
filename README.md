# Nurture Clinic — website (PHP)

A 5-page PHP site: Home, About, Doctors, Services, Contact.

## Structure
```
index.php              Home
about.php               About / mission & vision
doctors.php             Full doctor profiles
services.php            Full service list
contact.php             Address, hours, and the inquiry form (POST handling + mail())
includes/data.php       All editable content: clinic info, doctors, services, nav links
includes/header.php     Shared <head> + nav, included at the top of every page
includes/footer.php     Shared footer + closing tags, included at the bottom of every page
assets/style.css        One shared stylesheet for the whole site
inquiries.log           Created automatically the first time someone submits the form
```

## Running it
You need a PHP-enabled server — this won't run by double-clicking the file or
opening it in a plain static file server.

**Quickest way to try it locally**, from inside this folder:
```
php -S localhost:8000
```
Then open http://localhost:8000 in a browser.

**On a real host**: upload the whole folder to any shared host or server with
PHP 7.4+, keeping the folder structure intact.

## Editing content
Everything text-based — the clinic's name, address, the doctors' bios, the
service list, the navigation links — lives in `includes/data.php`. Change it
there and it updates on every page automatically.

## The contact form
`contact.php` handles its own form submission:
- Validates that a name and phone number were entered.
- Appends every inquiry to `inquiries.log` in this folder (date, name, phone, message) — a simple record you can check even if mail isn't set up.
- Attempts to email the inquiry to the address in `$clinic['inquiry_email']` inside `includes/data.php` via PHP's built-in `mail()`.

`mail()` only actually delivers email if the server it runs on has outgoing
mail configured (most real shared hosting does out of the box; a local dev
machine usually does not, without extra setup like `sendmail` or a tool like
MailHog). If you want reliable delivery regardless of server mail config, swap
`sendInquiry()` in `contact.php` for an SMTP-based library such as PHPMailer.

**Before going live**, update in `includes/data.php`:
- `inquiry_email` — the real inbox that should receive appointment requests.
- Consultation hours: the phone number (+91 93556 22308) is now in `includes/data.php` and shown on the Contact page and footer, but exact hours are still "By appointment" until the clinic confirms them.
- Dr. Amita Bansal's profile (qualifications, experience, second clinic in Sector 104) was updated from dramitabansal.com. Confirm the `education` lines and the experience figure before going live.
