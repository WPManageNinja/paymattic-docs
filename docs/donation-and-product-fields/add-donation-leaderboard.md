---
title: "Donation Leaderboard"
category: "Donation and Product Fields"
---
# Add a Donation Leaderboard

[Paymattic](https://paymattic.com/) allows you to create and display an engaging donation leaderboard on your WordPress site. This feature helps track donations, showcase top contributors, and encourage donor participation. This guide will show you how to set up and customize your donation leaderboard.

:::warning Pro Feature
Donation Leaderboard is a Premium Feature of the Paymattic Plugin. You need Paymattic Pro to use this feature.
:::

::: tip Benefits
1. Increase donor engagement
2. Create healthy competition
3. Recognize top contributors
4. Track donation progress
5. Encourage repeat donations
:::

## Setting Up the Donation Leaderboard

You can configure the leaderboard either through Global Settings (affects all forms) or Form-specific Settings (affects a single form).

### Method 1: Global Settings Configuration

1. Go to **Settings** from the **Paymattic** navbar
2. Select the **Donor Leaderboard** tab from the left sidebar
3. Configure your settings (detailed below)
4. Click **Save Settings** to apply changes

![Donor Leaderboard Settings Page](/images/donation-and-product-fields/add-donation-leaderboard/Donor-Leaderboard-Settings-Page-scaled.webp)

### Method 2: Form-Specific Configuration

1. Go to **All Forms** from the **Paymattic Navbar**
2. Find your target form
3. Click the **Three-dot-icon** to open **Settings**
4. Select the **Leaderboard** tab
5. Configure your settings
6. Click **Save Settings**

![Form-specific Settings Access](/images/donation-and-product-fields/add-donation-leaderboard/Specific-forms-settings-option-scaled.webp)

![Form-specific Leaderboard Settings](/images/donation-and-product-fields/add-donation-leaderboard/Donation-leaderbord-settings-under-a-specific-forms-settings-scaled.webp)

::: tip
The settings options are identical whether you configure them globally or per form. Form-specific settings take precedence over global settings.
:::

## Leaderboard Configuration Options

### Display Settings

1. **Template Selection**:
   - Choose from two fully customizable templates
   - Each template offers different visual layouts

2. **Visibility Options**:
   - **Disable**: Turn off leaderboard display. In a form's own settings, turn the **Visibility Of Donation Leaderboard** switch off to hide that form's leaderboard
   - **For all forms**: Show combined donations across all forms
   - **For specific form**: Display donations from a selected form only

3. **Display Elements**:
   - Total collected donation amount
   - Donor names
   - Donor avatars
   - Number of donors per page

### Sorting and Filtering

1. **Donor List Order**:
   - **Top Donor First**: Sort by donation amount (highest to lowest)
   - **Newest First**: Sort by donation date (newest to oldest)

2. **Initial Raised Amount**:
   - Enter an amount you have already raised, such as offline donations
   - This amount is added to the total raised shown on the leaderboard

### How Donations Are Counted

- Only **paid** donations made through the [Donation Progress Item](/add-donation-progress) field are counted. Pending and failed payments are not included.
- Donations made with the same email address are grouped under one donor.
- The total raised and the number of donations include all donors, not only the ones shown on the current page.
- The leaderboard lists up to 100 donors. Visitors can click **Load More** to see more donors, up to this limit.

::: tip
If your leaderboard shows the wrong totals or top donors, or still appears after you disable it for a form, update Paymattic to version 4.6.30 or later.
:::

## Adding the Leaderboard to Your Site

### Step 1: Get the Shortcode

1. Access the **Donation Leaderboard Settings** page
2. Locate the **Shortcode** in the top right corner
3. Copy the shortcode

![Copy Leaderboard Shortcode](/images/donation-and-product-fields/add-donation-leaderboard/Copy-ShortCode-scaled.webp)

### Step 2: Add to Your Page

1. Edit your target page or post
2. Paste the shortcode where you want the leaderboard to appear
3. Update/publish the page

![Add Shortcode to Page](/images/donation-and-product-fields/add-donation-leaderboard/Paste-the-shortcode-into-Donation-Page-scaled.webp)

### Step 3: Preview

Your leaderboard will now be visible on your page:

![Donation Leaderboard Preview](/images/donation-and-product-fields/add-donation-leaderboard/Preview-of-Donation-Leaderboard.webp)

## Best Practices

::: tip Optimization Tips
1. **Strategic Placement**:
   - Place the leaderboard where donors will see it
   - Consider featuring it on your homepage or donation page
   
2. **Display Settings**:
   - Show enough donors to encourage participation
   - Keep the list manageable (10-20 entries recommended)
   
3. **Recognition**:
   - Consider donor privacy preferences
   - Allow donors to opt-out of public display
   
4. **Regular Updates**:
   - Keep the leaderboard current
   - Consider periodic resets for campaigns
:::

::: warning Important
Always respect donor privacy and provide clear information about how their information will be displayed on the leaderboard.
:::

::: tip Need Help?
If you have questions or need assistance, our [support team](https://wpmanageninja.com/support-tickets/) is ready to help!
:::