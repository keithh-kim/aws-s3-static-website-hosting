<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Host a Website on Amazon S3

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-host-a-website-on-s3)

**Author:** Keith Kimani  
**Email:** keithh.kimani@gmail.com

---

![Image](http://learn.nextwork.org/blissful_purple_fierce_pigeon/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Introducing Today's Project!

### Project overview

In this project, I will demonstratehow to use amazon s3 to host websites I'm doing this project to learn more about amazon s3

### Tools and concepts

Services I used were Amazon S3 Key concepts I learnt include Bucket policies, Hosting static websites on amazon S3, ACLS etc

### Time, challenges, and wins

This project took me approximately 30 min to an hour The most challenging part was the bucket policies and understanding the ACL's  It was most rewarding to see a hosted website on amazon S3

---

## How I Set Up an S3 Bucket

### What I did in this step

In this step, I will host a website on s3 because i want to learn how s3 works in hosting static websites

### How long it took to create the bucket

Creating an S3 bucket took me a few minutes

### Region selection

The Region I picked for my S3 bucket wasus esat 1 (virginia) because its the default and there are no african servers available


### Understanding bucket name uniqueness

S3 bucket names are globally unique! This means no aws account can share the same bucket name unless you delete it

![Image](http://learn.nextwork.org/blissful_purple_fierce_pigeon/uploads/aws-host-a-website-on-s3_ba6d42ad)

---

## Upload Website Files to S3

### What I did in this step

In this step we are uploading html and ziped image folder to s3

### Files I uploaded

I uploaded two files to my S3 bucket the html and the ziped docs

### How the files work together

Both files are necessary for this project as one has the wesite itself and the other contains the images

![Image](http://learn.nextwork.org/blissful_purple_fierce_pigeon/uploads/aws-host-a-website-on-s3_a265af88)

---

## Static Website Hosting on S3

### What I did in this step

In this step, I will configure static webhosting to access the website via the bucket

### Understanding website hosting

Website hosting means making your website public on the internet

### How I enabled website hosting

To enable website hosting with my S3 bucket, I allowed static webhosting in the permissions tab

### Access Control Lists (ACLs)

An ACL is a set of rules that decides who can access what object in an s3 bucket

![Image](http://learn.nextwork.org/blissful_purple_fierce_pigeon/uploads/aws-host-a-website-on-s3_c22c54c0)

---

## Bucket Endpoints

### Understanding bucket endpoint URLs

Once static website is enabled, S3 produces a bucket endpoint URL, which is like a link to access your hosted website

### What I saw when I tested the endpoint

When I first visited the bucket endpoint URL, I saw... The reason for this error was the ACLS were not setup so the files were private by default

![Image](http://learn.nextwork.org/blissful_purple_fierce_pigeon/uploads/aws-host-a-website-on-s3_22ce4daf)

---

## Success!

### What I did in this step

In this step, I will host my website on amazon s3 to make it accessible on the internet

### How I resolved the 403 error

We made the objects in our S3 bucket public through Acess control lists (ACL's)

![Image](http://learn.nextwork.org/blissful_purple_fierce_pigeon/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Bucket Policies

### What I did in this extension

We are setting bucket policies to prevent deletion of objects

### Understanding bucket policies

Bucket policies are a set of rules that control what a user can do to objects in a bucket and also access of objects

![Image](http://learn.nextwork.org/blissful_purple_fierce_pigeon/uploads/aws-host-a-website-on-s3_sm2sm2sm)

### What my bucket policy does

My bucket policy prevents deletion of s3 objects

---

---
