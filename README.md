<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Host a Website on Amazon S3

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-host-a-website-on-s3)

**Author:** Ariel Gronzales  
**Email:** lillihaasee@gmail.com

---

![Image](http://learn.nextwork.org/relaxed_pink_smart_taranui/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Introducing Today's Project!

In this project, I will demonstrate how to host a webside with S3.

### Tools and concepts

Services I used were S3 . Key concepts I learnt include how to create a webiste with AWS S3 and how to make it public. 

### Project reflection

This project took me approximately 1 hour.

---

## How I Set Up an S3 Bucket

Creating an S3 bucket took me 2 min.

N Virginia

S3 bucket names are globally unique! This means that no one else can have the same name.

![Image](http://learn.nextwork.org/relaxed_pink_smart_taranui/uploads/aws-host-a-website-on-s3_ba6d42ad)

---

## Upload Website Files to S3

### index.html and image assets

I uploaded two files to my S3 bucket - they were the HTML file and the folder with the Pictures.

Both files are necessary for this project as the website needs to look like something

![Image](http://learn.nextwork.org/relaxed_pink_smart_taranui/uploads/aws-host-a-website-on-s3_a265af88)

---

## Static Website Hosting on S3

Website hosting means storing a website file on a server.

To enable website hosting with my S3 bucket, I change the settings under static settings.

An ACL is a List that defines who has access to this bucked.

![Image](http://learn.nextwork.org/relaxed_pink_smart_taranui/uploads/aws-host-a-website-on-s3_c22c54c0)

---

## Bucket Endpoints

Once static website is enabled, S3 produces a bucket endpoint URL, which is URL that takes you to the website you are hosting.

When I first visited the bucket endpoint URL, I saw a access denide error 

![Image](http://learn.nextwork.org/relaxed_pink_smart_taranui/uploads/aws-host-a-website-on-s3_22ce4daf)

---

## Success!

To resolve this 403 Forbidden error, I made the files public.

![Image](http://learn.nextwork.org/relaxed_pink_smart_taranui/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Bucket Policies

---

---
