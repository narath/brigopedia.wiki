To add a feedback form to your wiki, you will need to

# 1. Setup a google form that you can post to

Create and publish the form.

Do a test post, opening up the developer console before you do it.

After the post, copy the url that it posted to, and update that below.

Click on the post request, and look at the data submitted. From that list you can see the fields submitted below that you need to add to the htmlet.

# 2. copy the htmllet and update it with your form URL.

```
<form action="https://docs.google.com/forms/d/ID_GOES_HERE/formResponse?embedded=true" method="POST" id="ss-form" target="_self" onsubmit="">
<div class="ss-form-question errorbox-good" role="listitem">
<div dir="ltr" class="ss-item  ss-paragraph-text"><div class="ss-form-entry">
<label class="ss-q-item-label" for="entry_ID_HERE"><div class="ss-q-title">Please let us know how things are going. Submit any residency or brigopedia feedback here!
</div>
<div class="ss-q-help ss-secondary-text" dir="ltr"></div></label>
<textarea style="width:100%" name="entry.ID_HERE" rows="3" cols="0" class="ss-q-long" id="entry_ID_HERE" dir="auto" aria-label="Please let us know how things are going. Submit any residency or brigopedia feedback here!  "></textarea>
</div></div></div>
<input type="hidden" name="draftResponse" value="[,,&quot;GET_FROM_THE_FORM&quot;]
">
<input type="hidden" name="pageHistory" value="0">


<input type="hidden" name="fbzx" value="GETFROMTHEFORM">

<div class="ss-item ss-navigate">
<input type="submit" name="submit" value="Submit" id="ss-submit" class="jfk-button jfk-button-action ">
</div></form>
```

# 3. Insert the htmlet in the code

    <htmlet>yourhtmletnamehere</htmlet>

# 4. Test it

# 5. For the form responses, add email notification when the form is completed.

