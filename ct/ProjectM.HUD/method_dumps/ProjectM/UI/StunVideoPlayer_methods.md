Type: StunVideoPlayer


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunVideoPlayer
	System.Boolean get_isPlaying()
		UnityEngine.Video.VideoPlayer player = this.Player

		System.Boolean isPlaying = player.isPlaying
		return isPlaying
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunVideoPlayer
	System.Void SetAsset(ProjectM.UI.StunVideoAsset videoAsset)
		this.VideoAsset = videoAsset
		UnityEngine.Video.VideoPlayer player = this.Player
		UnityEngine.Video.VideoClip videoClip = videoAsset.VideoClip

		player.clip = videoClip
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunVideoPlayer
	System.Void Play()
		UnityEngine.Video.VideoPlayer player = this.Player

		player.Play()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunVideoPlayer
	System.Void Update()
		UnityEngine.RectTransform subtitleHolder = this.SubtitleHolder
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(subtitleHolder, local3) //(Object x, Object y)

		if (boolean != False)
		      = this.
		    UnityEngine.RectTransform subtitleHolder2 = this.SubtitleHolder

		    StunShared.UI.UIHelper.SetActive(subtitleHolder2, local3) //(RectTransform transform, Boolean isActive)
		endif
        
		ulong local7 = 0
		this._CurrentSubtitleEntry = local7
		this._CurrentSubtitleEntry.has_value = local7
		this. = local7
		this. = local7
		ProjectM.UI.StunVideoAsset videoAsset = this.VideoAsset
		ulong local10 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(videoAsset, local10) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1827C01B2
        endif
		UnityEngine.Video.VideoPlayer player = this.Player

		System.Boolean isPlaying = player.isPlaying

		if (isPlaying == False)
            goto INSN_1827C01B2
        endif
		ProjectM.UI.StunVideoAsset videoAsset2 = this.VideoAsset
		UnityEngine.Video.VideoPlayer player2 = this.Player
		ProjectM.UI.SubtitleEntry[] subtitleEntries = videoAsset2.SubtitleEntries

		System.Double time = player2.time
		ulong local20 = 0
		System.Int32 length = subtitleEntries.Length

		while (local20 < length)
		    System.Int32 length2 = subtitleEntries.Length
		    System.Int32 0 = 0
		    ProjectM.UI.SubtitleEntry subtitleEntry = subtitleEntries[]

		    if (local20 > length)
		        length = length2

		        if (local20 <= length2)
		        endif
                
		        local20 += 1
		    endwhile
            
		    goto INSN_1827C01B2
            
		    ulong local24 = 0
		    System.Int32 0 = 0
		    ProjectM.UI.SubtitleEntry subtitleEntry2 = subtitleEntries[]

		    ..ctor()
		    this._CurrentSubtitleEntry = local24
		    this. = local24

		    INSN_1827C01B2:

		    if ( == 0)
                goto INSN_1827C029D
            endif
		    LocalizedText subtitle = this.Subtitle
		    ulong local28 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(subtitle, local28) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_1827C029D
            endif
		    UnityEngine.RectTransform subtitleHolder3 = this.SubtitleHolder
		    ulong local32 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(subtitleHolder3, local32) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_1827C029D
            endif
		    LocalizedText subtitle2 = this.Subtitle

		    T value = .Value

		    subtitle2.Set()
		    UnityEngine.RectTransform subtitleHolder4 = this.SubtitleHolder

		    UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(subtitleHolder4) //(RectTransform layoutRoot)

		    INSN_1827C029D:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunVideoPlayer
	System.Void Stop()
		UnityEngine.Video.VideoPlayer player = this.Player

		player.Stop()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunVideoPlayer
	System.Void .ctor()

		base..ctor()
		return


