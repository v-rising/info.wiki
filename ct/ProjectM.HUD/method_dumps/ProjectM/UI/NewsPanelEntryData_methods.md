Type: NewsPanelEntryData


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntryData
	System.String get_ImageUrlHash()
		System.String _ImageUrlHash = this._ImageUrlHash
		return _ImageUrlHash



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntryData
	System.Boolean get_HasLink()
		System.Boolean _HasLink = this._HasLink
		return _HasLink



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntryData
	System.Void Process()
		System.String imageURL = this.ImageURL

		System.String string = ProjectM.UI.NewsPanelEntry.ComputeSha256Hash(imageURL) //(String rawString)
		this._ImageUrlHash = string
		System.String linkURL = this.LinkURL

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(linkURL) //(String value)

		if (isNullOrEmpty != False)
		    ulong local7 = 0
		    this._HasLink = local7
		    return
		endif
        
		System.String linkURL2 = this.LinkURL

		System.Boolean boolean = linkURL2.StartsWith("https://") //(String value)
		this._HasLink = boolean
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntryData
	System.Void .ctor()

		base..ctor()
		return


