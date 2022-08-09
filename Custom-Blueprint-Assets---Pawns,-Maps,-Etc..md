This will be a quick tutorial for creating custom assets from super complicated original assets without needing to fully recreate the asset in the editor.

Find and copy the asset you want to duplicate and add custom code to.

![image](https://user-images.githubusercontent.com/73571427/183555959-4d731888-6443-46e2-bb01-925dac8504ae.png)

You can do this after cooking as well, but copy/paste the asset into the folder you're going to pak.

![image](https://user-images.githubusercontent.com/73571427/183556322-33259332-b978-42b9-adab-ee8d04da891b.png)

Rename it to anything other than its original name. 

![image](https://user-images.githubusercontent.com/73571427/183556397-9c29de63-9581-4fec-bfa1-cf82c9ef50f5.png)

Open the asset in uassetgui and find any references to self.

![image](https://user-images.githubusercontent.com/73571427/183556457-d6d5d32e-9f17-45f8-a617-ec78e0d25893.png)

Rename to the same as the renamed asset.

![image](https://user-images.githubusercontent.com/73571427/183556495-2df55837-b452-4ca3-95b9-e2d932ac813f.png)

![image](https://user-images.githubusercontent.com/73571427/183556520-cd8d1459-d876-4086-9173-a274eab77b91.png)

![image](https://user-images.githubusercontent.com/73571427/183556543-0fa2141a-692c-4fb6-9584-db168e326860.png)

Go to view->refresh nodes to see the changes.

![image](https://user-images.githubusercontent.com/73571427/183556617-2d6966bd-6bd8-4028-bbbb-efbda336bd6d.png)


Save the asset.

![image](https://user-images.githubusercontent.com/73571427/183556636-4e57cbc1-5e52-470f-a18d-696d21a53f87.png)


Now, open TresGame in UE.






