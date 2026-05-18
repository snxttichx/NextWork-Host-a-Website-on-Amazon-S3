<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Host a Website on Amazon S3

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-host-a-website-on-s3)

**Author:** NATTICHA SUKHAWAT  
**Email:** 6631502015@lamduan.mfu.ac.th

---

![Image](http://learn.nextwork.org/appreciative_gray_fierce_tapir/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Introducing Today's Project!

### Project overview

Today, we are learning how to host a website using Amazon S3. 


### Tools and concepts

In this project, I learned how to use Amazon S3 to host a static website, including creating a bucket, uploading website files, and enabling static website hosting. I also learned about access control concepts such as ACLs and bucket policies, how to make objects publicly accessible, and how to troubleshoot errors like the 403 Forbidden error. Additionally, I learned how to use bucket policies to control specific actions, such as preventing file deletion.

### Time, challenges, and wins

It took me around 30 minutes to complete this project, including setting up the bucket, uploading files, configuring permissions, and testing the website.

---

## How I Set Up an S3 Bucket

### What I did in this step

In this step, we will open Amazon S3 and create a bucket, which acts as a storage space to hold all the files for our website, such as HTML, CSS, and images.

### How long it took to create the bucket

It only took a few seconds to create an S3 bucket, as AWS provisions the storage almost instantly.

### Region selection

I selected the Asia Pacific (Thailand) region because it is geographically closest to my location. Choosing a nearby region helps reduce latency and improves the loading speed of the website for users in my area.


### Understanding bucket name uniqueness

S3 buckets have to be globally unique, which means the bucket name must be one of a kind across all AWS users worldwide. No two buckets can have the same name, because each bucket is accessed using a unique URL.

![Image](http://learn.nextwork.org/appreciative_gray_fierce_tapir/uploads/aws-host-a-website-on-s3_ba6d42ad)

---

## Upload Website Files to S3

### What I did in this step

In this step, we are uploading the website content to the S3 bucket. This includes downloading the HTML file and images, then uploading them into the bucket so they can be used to build and display the website.

### Files I uploaded

I uploaded two files to my S3 bucket - they were index.html and folder of images

### How the files work together

Both files are necessary for this project as a component of the website

![Image](http://learn.nextwork.org/appreciative_gray_fierce_tapir/uploads/aws-host-a-website-on-s3_a265af88)

---

## Static Website Hosting on S3

### What I did in this step

In this step, we are configuring the S3 bucket to enable static website hosting, which allows the uploaded files to be served as a website. Then, we access the public endpoint URL to view the website on the internet.

### Understanding website hosting

Website hosting means storing website files (such as HTML, CSS, and images) on a server and making them accessible on the internet so users can visit the website through a URL.

### How I enabled website hosting

I enabled website hosting by going to the S3 bucket properties, turning on static website hosting, and specifying the index document (such as index.html). This allowed the bucket to serve the files as a website through a public URL.

### Access Control Lists (ACLs)

An Access Control List (ACL) is a permission system in Amazon S3 that controls who can access a bucket or its objects and what actions they can perform, such as reading or writing files.

In this project, I enabled ACLs so that I could manage access permissions directly at the bucket and object level.

![Image](http://learn.nextwork.org/appreciative_gray_fierce_tapir/uploads/aws-host-a-website-on-s3_c22c54c0)

---

## Bucket Endpoints

### Understanding bucket endpoint URLs

A bucket website endpoint URL is the public web address provided by Amazon S3 that allows users to access the hosted static website. It is used to view the website in a browser after static website hosting is enabled.

### What I saw when I tested the endpoint

When I visited the bucket website endpoint URL, I saw an Access Denied (403 Forbidden) error message. This happened because the objects (HTML and image files) in the bucket were still private and not accessible to the public.

![Image](http://learn.nextwork.org/appreciative_gray_fierce_tapir/uploads/aws-host-a-website-on-s3_22ce4daf)

---

## Success!

### What I did in this step

In this step, we are making the objects (website files) in the S3 bucket publicly accessible by updating their permissions. This allows anyone on the internet to view the files, so the website can be displayed correctly through the public URL.

### How I resolved the 403 error

I resolved the 403 Forbidden error by making the objects in the S3 bucket public. Since I enabled ACLs, I updated the permissions of the HTML and image files to allow public read access, so anyone can view the website files through the endpoint URL.

![Image](http://learn.nextwork.org/appreciative_gray_fierce_tapir/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Bucket Policies

### What I did in this extension

In this secret mission, we are creating and applying a bucket policy to control access to our S3 objects. Specifically, we are preventing users from deleting the index.html file, then testing the policy to make sure the restriction works correctly.

### Understanding bucket policies

A bucket policy is a JSON-based access control mechanism in Amazon S3 that defines what actions are allowed or denied for specific users or groups on a bucket and its objects. It provides more advanced and flexible control over permissions compared to ACLs.

![Image](http://learn.nextwork.org/appreciative_gray_fierce_tapir/uploads/aws-host-a-website-on-s3_sm2sm2sm)

### What my bucket policy does

My bucket policy denies all users from deleting the index.html file in the S3 bucket. This ensures that the main website file cannot be accidentally or intentionally removed, helping protect the website from being broken.

---

---
