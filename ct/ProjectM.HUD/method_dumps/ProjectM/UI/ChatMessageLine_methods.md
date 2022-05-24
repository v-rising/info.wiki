Type: ChatMessageLine


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ChatMessageLine
	System.Boolean Set(System.String text, ProjectM.Network.ServerChatMessageType messageType, ProjectM.UI.MessageFromType fromType, ProjectM.UI.ChatColorsAsset colors, System.Single fontSize, System.Boolean focused)
		ulong local7 = 0
		System.Int32 local8 = messageType.value__

		if (messageType != 6)
		    TMPro.TMP_Text chatLine = this.ChatLine

		    chatLine.text = text
		else
		    System.String _LastText = this._LastText

		    System.Boolean boolean = System.String.op_Inequality(_LastText, text) //(String a, String b)

		    if (boolean != False)
		        this._T = 0
		    endif
            
		    TMPro.TMP_Text chatLine2 = this.ChatLine

		    chatLine2.text = text
		    TMPro.TMP_Text chatLine3 = this.ChatLine

		    System.String parsedText = chatLine3.GetParsedText()
		    System.Int32 m_stringLength = parsedText.m_stringLength
		    System.Single single = this._T
		      =  * .

		    [instruction error - managed method being called is null]

		    if (parsedText != 0)
                goto INSN_18299BE67
            endif

		    if (1 <= single)
                goto INSN_18299BE6A
            endif

		    INSN_18299BE67:

		    INSN_18299BE6A:
		    TMPro.TMP_Text chatLine4 = this.ChatLine

		    chatLine4.maxVisibleCharacters = local7
		    System.Boolean local21 = local7 != m_stringLength
		endif
        
		TMPro.TMP_Text chatLine5 = this.ChatLine

		chatLine5.set_fontSize()
		this._LastText = text
		System.Int32 local24 = local8 - 1

		if (local24 > 6)
            goto INSN_18299C03F
        endif
		 += constant24
		TMPro.TMP_Text chatLine6 = this.ChatLine
		 += 680
		//UNKNOWN CLASS OFFSET READ HERE
		TMPro.TMP_Text chatLine7 = this.ChatLine
		 += 680
		//UNKNOWN CLASS OFFSET READ HERE
		TMPro.TMP_Text chatLine8 = this.ChatLine
		 += 680
		//UNKNOWN CLASS OFFSET READ HERE
		TMPro.TMP_Text chatLine9 = this.ChatLine
		 += 680
		//UNKNOWN CLASS OFFSET READ HERE
		TMPro.TMP_Text chatLine10 = this.ChatLine
		 += 680
		//UNKNOWN CLASS OFFSET READ HERE
		TMPro.TMP_Text chatLine11 = this.ChatLine
		 += 680
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18299C03F:
		TMPro.TMP_Text chatLine12 = this.ChatLine

		UnityEngine.Color white = UnityEngine.Color.white

		chatLine12.set_color()
		TMPro.TMP_Text chatLine13 = this.ChatLine

		chatLine13.set_raycastTarget()
		ulong local43 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		this._T = deltaTime
		return local21
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ChatMessageLine
	System.Void .ctor()

		base..ctor()
		return


