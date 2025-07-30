# WP RAG Installation and Setup Guide

This guide will walk you through the process of installing and setting up the WP RAG plugin, which enables RAG (Retrieval-Augmented Generation) functionality using your WordPress post data.

## 📹 Video Walkthrough
For a visual demonstration of the installation and setup process, watch our step-by-step video guide:
[**Watch Installation & Setup Demo →**](https://www.loom.com/share/e8784d5bfa89449da64cde2bf0f9c0a9?sid=7c2af4a0-153a-4c0b-9be7-dbb75d04c26e)

## Installation

1. Download the plugin source code from the GitHub repository:  
   https://github.com/mobalab/wp-rag/releases

2. Upload the plugin to your WordPress installation:
   - Extract the downloaded source code
   - Upload the `wp-rag` directory to `<WordPress root>/wp-content/plugins/`
   - The final path should look like: `<WordPress root>/wp-content/plugins/wp-rag/`

3. Navigate to the WordPress plugins page in your admin dashboard and activate the WP RAG plugin.

   <img width="1314" alt="wp-rag-plugin-list" src="https://github.com/user-attachments/assets/51f0d430-ba49-4365-9dfc-8682c25c4301">


## Configuration

### Step 1: Register Your Site

1. In the WordPress admin dashboard, click on "WP RAG" in the left menu.
2. Go to "General Settings".
3. Click the "Register" button to initiate site verification.
   
   <img width="507" alt="wp-rag-before-registration" src="https://github.com/user-attachments/assets/f66ef9be-f3b8-4c92-877d-ca253ae0fc2a">

   > Note: The verification process may take a few seconds as our API server validates your WordPress site.

4. After successful verification, check the System Status on the main plugin page. You should see a green checkmark indicating "This WordPress site is verified."

   <img width="410" alt="wp-rag-status-1" src="https://github.com/user-attachments/assets/c5005d40-3bf5-4fdc-b84d-f8eadbb203e6">

### Step 2: Configure AI Settings

1. Navigate to "AI Configuration" from the left menu.
2. Enter your OpenAI API Key.
3. Click "Submit" to save the configuration.

   <img width="533" alt="wp-rag-set-openai-api-key" src="https://github.com/user-attachments/assets/7d0a5f67-e64a-411f-92b4-161f67236c26">


### Step 3: Import and Process Content

1. Return to the main plugin page.
2. Click the "Import" button to fetch posts from your WordPress site.
3. After the import completes, click the "Embed" button to generate embeddings for the imported posts.

### Step 4: Test and Deploy

1. Use the "Test Query" section on the main plugin page to verify that the chatbot is working correctly.
2. Once testing is successful, you can add the chatbot to any post or page using the following shortcode:
   ```
   [wp_rag_chat]
   ```
   <img width="645" alt="wp-rag-shortcode" src="https://github.com/user-attachments/assets/826d0cef-76b0-4ed1-a9b1-2418df4bc1b5">


## System Status Checklist

Before deploying the chatbot, ensure all these items show green checkmarks in the System Status:
- WordPress site verification
- OpenAI API Key configuration
- Post import completion
- Embedding generation completion

<img width="438" alt="wp-rag-status-4" src="https://github.com/user-attachments/assets/cb58536e-e5a2-4560-bdec-3d039fb90968">

## Support

If you encounter any issues during installation or setup, please open an issue on our GitHub repository.