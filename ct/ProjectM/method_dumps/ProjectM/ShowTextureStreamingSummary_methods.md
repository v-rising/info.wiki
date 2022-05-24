Type: ShowTextureStreamingSummary


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTextureStreamingSummary
	System.Void Start()
		this.HighestDesiredTextureMemory = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTextureStreamingSummary
	System.String HumanReadableSize(System.UInt64 size)
		ulong local2 = 0
		System.Single local3 = local2 * 9.536743E-07

		System.String string = System.String.Format("{0:0.0}M", "{0:0.0}M") //(String format, Object arg0)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTextureStreamingSummary
	System.Void ShowText(System.String text)
		ulong local2 = 0

		UnityEngine.GUISkin skin = UnityEngine.GUI.skin

		UnityEngine.Font font = skin.font

		System.Int32 lineHeight = font.lineHeight
		UnityEngine.Rect textRect = this.TextRect

		UnityEngine.GUI.Label(textRect, text) //(Rect position, String text)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTextureStreamingSummary
	System.Void OnGUI()
		ulong local2 = 0
		System.Single single = this.Y

		System.Int32 width = UnityEngine.Screen.width
		ulong local6 = 0

		System.Int32 height = UnityEngine.Screen.height
		ulong local8 = 0

		[instruction error - managed method being called is null]
		ulong local9 = 0
		this.TextRect = local8

		[instruction error - managed method being called is null]

		if (height == 0)

		    this.ShowText("Texture streaming unsupported") //(String text)
		endif
        
		ulong local11 = 0

		System.Boolean streamingMipmapsActive = UnityEngine.QualitySettings.streamingMipmapsActive

		if (streamingMipmapsActive == False)
            goto INSN_181E22DA6
        endif
		ulong local13 = 0

		System.Single streamingMipmapsMemoryBudget = UnityEngine.QualitySettings.streamingMipmapsMemoryBudget

		if (streamingMipmapsActive != False)
            goto INSN_181E22931
        endif

		INSN_181E22931:
		ulong local16 = 0

		System.UInt64 totalTextureMemory = UnityEngine.Texture.totalTextureMemory

		if (totalTextureMemory == 0)
            goto INSN_181E22D9D
        endif
		ulong local18 = 0

		System.UInt64 desiredTextureMemory = UnityEngine.Texture.desiredTextureMemory

		if (desiredTextureMemory <= this.HighestDesiredTextureMemory)
            goto INSN_181E229BB
        endif
		ulong local20 = 0

		System.UInt64 desiredTextureMemory2 = UnityEngine.Texture.desiredTextureMemory
		this.HighestDesiredTextureMemory = desiredTextureMemory2

		INSN_181E229BB:
		ulong local22 = 0

		System.Single streamingMipmapsMemoryBudget2 = UnityEngine.QualitySettings.streamingMipmapsMemoryBudget
		System.Single local24 = streamingMipmapsMemoryBudget2 * 1048576

		if (local24 >= 9.223372036854776E+18)
            goto INSN_181E229EF
        endif
		System.Int64 local26 = 0x8000000000000000

		INSN_181E229EF:
		 += local26
		ulong local27 = 0

		System.UInt64 desiredTextureMemory3 = UnityEngine.Texture.desiredTextureMemory
		System.Int64 local30 = desiredTextureMemory3 * 100

		System.String string = this.HumanReadableSize(single) //(UInt64 size)

		System.String string2 = System.String.Format("Memory budget utilisation {0:0.0}% of {1} texture budget", desiredTextureMemory3, string) //(String format, Object arg0, Object arg1)

		this.ShowText(string2) //(String text)
		System.UInt64 highestDesiredTextureMemory = this.HighestDesiredTextureMemory

		if (highestDesiredTextureMemory > )
            goto INSN_181E22BBD
        endif
		ulong local38 = 0

		System.UInt64 totalTextureMemory2 = UnityEngine.Texture.totalTextureMemory
		System.UInt64 highestDesiredTextureMemory2 = this.HighestDesiredTextureMemory
		ulong local41 = 0
		desiredTextureMemory3 = totalTextureMemory2

		System.UInt64 totalTextureMemory3 = UnityEngine.Texture.totalTextureMemory
		desiredTextureMemory3 -= highestDesiredTextureMemory2
		highestDesiredTextureMemory = desiredTextureMemory3

		System.String string3 = this.HumanReadableSize(highestDesiredTextureMemory) //(UInt64 size)
		System.Int64 local45 = highestDesiredTextureMemory2 * 100
		ulong local46 = 0
		ulong local48 = 0

		System.UInt64 totalTextureMemory4 = UnityEngine.Texture.totalTextureMemory

		System.String string4 = this.HumanReadableSize(totalTextureMemory4) //(UInt64 size)

		System.String string5 = System.String.Format("Memory saving at least {0} with streaming enabled ( at {1:0.0}% of original {2}) - ignoring caching", string3, string3, string4) //(String format, Object arg0, Object arg1, Object arg2)

		this.ShowText(string5) //(String text)

		INSN_181E22BBD:
		string5 -= 

		System.String string6 = this.HumanReadableSize()

		System.String string7 = System.String.Format("Memory exceeds budget by {0}", string6) //(String format, Object arg0)

		this.ShowText(string7) //(String text)

		if (local46 > single)
            goto INSN_181E22C62
        endif
		ulong local60 = 0

		System.UInt64 desiredTextureMemory4 = UnityEngine.Texture.desiredTextureMemory

		if (desiredTextureMemory4 <= )
            goto INSN_181E22CAE
        endif
		ulong local62 = 0

		System.UInt64 desiredTextureMemory5 = UnityEngine.Texture.desiredTextureMemory

		System.String string8 = this.HumanReadableSize(desiredTextureMemory5) //(UInt64 size)

		INSN_181E22C62:
		ulong local66 = 0

		System.UInt64 desiredTextureMemory6 = UnityEngine.Texture.desiredTextureMemory
		desiredTextureMemory5 = desiredTextureMemory6

		System.String string9 = this.HumanReadableSize(desiredTextureMemory5) //(UInt64 size)

		System.String string10 = System.String.Format("Reduce the Memory Budget closer to {0}", string9) //(String format, Object arg0)

		this.ShowText(string10) //(String text)

		INSN_181E22CAE:
		ulong local73 = 0

		System.UInt64 totalTextureMemory5 = UnityEngine.Texture.totalTextureMemory
		ulong local75 = 0

		System.UInt64 nonStreamingTextureMemory = UnityEngine.Texture.nonStreamingTextureMemory
		totalTextureMemory5 -= nonStreamingTextureMemory
		System.Int64 local78 = totalTextureMemory5 * 100
		ulong local79 = 0

		System.UInt64 totalTextureMemory6 = UnityEngine.Texture.totalTextureMemory
		ulong local81 = 0

		if (local81 <= single)
            goto INSN_181E22D6B
        endif

		System.String string11 = System.String.Format("Mark more textures streaming to improve savings ({0:0.0}% texture memory marked as streaming)", totalTextureMemory6) //(String format, Object arg0)

		this.ShowText(string11) //(String text)

		INSN_181E22D6B:
		ulong local85 = 0

		System.Boolean streamingTextureDiscardUnusedMips = UnityEngine.Texture.streamingTextureDiscardUnusedMips

		if (streamingTextureDiscardUnusedMips != False)
            goto INSN_181E22DB8
        endif

		INSN_181E22D9D:

		INSN_181E22DA6:

		this.ShowText("Texture streaming disabled") //(String text)

		INSN_181E22DB8:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTextureStreamingSummary
	System.Void .ctor()
		this.X = 10
		this.Y = 20
		this.MemoryBudgetPercentThreshold = 80
		this.TextureStreamingPercentThreshold = 50

		base..ctor()
		return


