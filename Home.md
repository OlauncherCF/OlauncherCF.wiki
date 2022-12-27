# Welcome to the Olauncher wiki!

## Help by translating the app to your language

Here is a quick guide for translators who want to help Olauncher CF, here are some of the possible methods:

### Crowdin

The easiest way to translate OlauncherCF is via [Crowdin](https://crowdin.com/project/olaunchercf)

<details>
<summary> Old method</summary>

### Open a pull request

This is the preferred way.

- Fork the repository
![Screenshot_20220703-115618](https://user-images.githubusercontent.com/36798218/177034579-c26b46f4-79ae-486f-9283-7065e688f7f8.jpg)


- Copy the `strings.xml` file located in `Olauncher/app/src/main/res/values`
![Screenshot_20220703-115208](https://user-images.githubusercontent.com/36798218/177035171-664ba720-fe5d-4e5d-9b3d-af7c2ab8a785.jpg)


- Create a folder `values-[your-language-code]` (_like_ `values-es` for Spanish language)
in `Olauncher/app/src/main/res/` for the translated strings.xml file.
![Screenshot_20220703-120840__01](https://user-images.githubusercontent.com/36798218/177035327-1b066f77-7047-4f98-926e-0881e0c6632b.jpg)

>Tip 1: to create a file subdirectory, simply add a slash (/) after the folder name to enter the folder and be able to create the files there

>Tip 2: [here is a list of country codes](https://countrycode.org/) 

>Tip 3: - Translate all texts between the `<string>` and `</string>` tags.

>Tip 4: Remember to insert a backslash `\` before any apostrophe `'`

- once your translated `strings.xml` file has been created and filled in, click on the "create new file" button

- Perform the same operation for the files:    
 * full_description.txt  
 * short_description.txt  
located in `Olauncher/fastlane/metadata/android/en-US`
![Screenshot_20220703-122700](https://user-images.githubusercontent.com/36798218/177035591-08eaa927-d685-43d5-a8bd-282035ada107.jpg)


- Create a folder named like `en-US` **but using your country code**  in `Olauncher/fastlane/metadata/android/` for translated description files, like for the strings.xml file...it's almost done ;-)

- With these three translated files in place, you can create the pull request, Or, if you want, make a few more small additions
![Screenshot_20220703-123644__01](https://user-images.githubusercontent.com/36798218/177035871-eefbea8d-a40f-47a3-8dd3-440c06bef670.jpg)


If you add a new translation there are some things that need to be added to the code.
If you know how, here is a checklist of things that need to be done, **This is optional, but facilitates the work of the developer**

In the file Constants.kt - ![EnumClassfile](https://user-images.githubusercontent.com/36798218/179224972-1c8421a2-c489-473b-9697-f06e886273a4.PNG)

- Add the language to the `Language` enum in `app/src/main/java/app/olaunchercf/data/Constants.kt` followed by a comma `,` (Please use the english name here)  
![EnumClass](https://user-images.githubusercontent.com/36798218/179225026-7d394478-5385-470e-a766-ae934933f546.PNG)

- Add the **native name** of the language to the `string()` method of the `Language` enum. (For example for `German` add `Deutsch`, for `Persian` add `فارسی`)  
![EnumClass2](https://user-images.githubusercontent.com/36798218/179225063-bce81fa0-23ab-463f-9542-658e3cf4fa8d.PNG)

- Add the country code to the `value()` method of the `Language` enum.  
![EnumClass3](https://user-images.githubusercontent.com/36798218/179225100-b362fa1c-1c94-4ac8-99bc-941d3bac6955.PNG)

And There you go! all you have to do is wait for the developer to merge your additions...

### Open an issue

If you are not familiar with pull requests, you can just open an issue and post your translation there

- simply download the latest version of these files:  
. [strings.xml](https://github.com/jooooscha/Olauncher/blob/main/app/src/main/res/values/strings.xml)  
. [full_description.txt](https://github.com/jooooscha/Olauncher/blob/main/fastlane/metadata/android/en-US/full_description.txt)  
. [short_description.txt](https://github.com/jooooscha/Olauncher/blob/main/fastlane/metadata/android/en-US/short_description.txt)

- Translate all texts between the `<string>` and `</string>` tags.
- Remember to insert a backslash `\` before any apostrophe `'`

- Open an [issue](https://github.com/jooooscha/Olauncher/issues/new) with the title: Translation in your-language

 - Share the three files in the body of the issue.

**The verification and addition of your translation will be done by the developer as soon as possible**

</details>


