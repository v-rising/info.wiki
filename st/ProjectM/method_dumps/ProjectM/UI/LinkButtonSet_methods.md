Type: LinkButtonSet


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinkButtonSet
	System.Void Awake()
		StunShared.UI.UI_Cache`1<ProjectM.UI.LinkButton> uI_Cache = new StunShared.UI.UI_Cache`1<ProjectM.UI.LinkButton>()

		uI_Cache..ctor()
		this._LinkButtonsCache = uI_Cache



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinkButtonSet
	System.Void Update()
		StunShared.UI.UI_Cache`1<ProjectM.UI.LinkButton> _LinkButtonsCache = this._LinkButtonsCache
		ulong local2 = 0

		_LinkButtonsCache.StartUpdate()
		ProjectM.UI.LinksDataAsset linksData = this.LinksData
		ProjectM.UI.LinkData[] links = linksData.Links
		System.Int32 length = links.Length

		if (local2 < length)
		    ProjectM.UI.LinkData linkData = links[local2]

		    if (linkData.Enabled != False)
		        StunShared.UI.UI_Cache`1<ProjectM.UI.LinkButton> _LinkButtonsCache2 = this._LinkButtonsCache
		        ulong local8 = 0

		        System.Boolean element = _LinkButtonsCache2.GetElement(local2, local8) //(T& element, Int32 index)

		        local2.SetData(linkData) //(LinkData linkData)
		    endif
            
		    local2 += 1
		endif
        
		StunShared.UI.UI_Cache`1<ProjectM.UI.LinkButton> _LinkButtonsCache3 = this._LinkButtonsCache

		_LinkButtonsCache3.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinkButtonSet
	System.Void .ctor()

		base..ctor()
		return


