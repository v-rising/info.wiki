Type: CreditsImageEntry


	Generated Pseudocode:

	Declaring Type: CreditsImageEntry
	System.Void SetData(UnityEngine.Sprite sprite, System.Single preSpacing, System.Single postSpacing, System.Single scale)
		UnityEngine.UI.Image image = this.Image

		image.sprite = sprite
		UnityEngine.UI.Image image2 = this.Image

		StunShared.UI.UIHelper.SetNativeSize(image2) //(Image image)
		UnityEngine.UI.Image image3 = this.Image

		UnityEngine.Transform transform = image3.transform

		transform.set_localScale()
		UnityEngine.RectTransform preSpacingRect = this.PreSpacingRect

		preSpacingRect.set_sizeDelta()
		UnityEngine.RectTransform postSpacingRect = this.PostSpacingRect

		postSpacingRect.set_sizeDelta()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CreditsImageEntry
	System.Void .ctor()

		base..ctor()
		return


