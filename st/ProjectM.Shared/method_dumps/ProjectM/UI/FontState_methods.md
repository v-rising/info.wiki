Type: FontState


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FontState
	TMPro.TMP_FontAsset get_normalFont()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FontState
	System.Void set_normalFont(TMPro.TMP_FontAsset value)
		this.m_NormalFont = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FontState
	TMPro.TMP_FontAsset get_highlightedFont()
		TMPro.TMP_FontAsset m_HighlightedFont = this.m_HighlightedFont
		return m_HighlightedFont



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FontState
	System.Void set_highlightedFont(TMPro.TMP_FontAsset value)
		this.m_HighlightedFont = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FontState
	TMPro.TMP_FontAsset get_pressedFont()
		TMPro.TMP_FontAsset m_PressedFont = this.m_PressedFont
		return m_PressedFont



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FontState
	System.Void set_pressedFont(TMPro.TMP_FontAsset value)
		this.m_PressedFont = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FontState
	TMPro.TMP_FontAsset get_selectedFont()
		TMPro.TMP_FontAsset m_SelectedFont = this.m_SelectedFont
		return m_SelectedFont



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FontState
	System.Void set_selectedFont(TMPro.TMP_FontAsset value)
		this.m_SelectedFont = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FontState
	TMPro.TMP_FontAsset get_disabledFont()
		TMPro.TMP_FontAsset m_DisabledFont = this.m_DisabledFont
		return m_DisabledFont



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FontState
	System.Void set_disabledFont(TMPro.TMP_FontAsset value)
		this.m_DisabledFont = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FontState
	System.Boolean Equals(ProjectM.UI.FontState other)

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
		    TMPro.TMP_FontAsset m_HighlightedFont = this.m_HighlightedFont
		    TMPro.TMP_FontAsset m_HighlightedFont2 = other.m_HighlightedFont

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(m_HighlightedFont, m_HighlightedFont2) //(Object x, Object y)

		    if (boolean2 != False)
		        TMPro.TMP_FontAsset m_PressedFont = this.m_PressedFont
		        TMPro.TMP_FontAsset m_PressedFont2 = other.m_PressedFont

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(m_PressedFont, m_PressedFont2) //(Object x, Object y)

		        if (boolean3 != False)
		            TMPro.TMP_FontAsset m_SelectedFont = this.m_SelectedFont
		            TMPro.TMP_FontAsset m_SelectedFont2 = other.m_SelectedFont

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(m_SelectedFont, m_SelectedFont2) //(Object x, Object y)

		            if (boolean4 != False)
		                TMPro.TMP_FontAsset m_DisabledFont = this.m_DisabledFont
		                TMPro.TMP_FontAsset m_DisabledFont2 = other.m_DisabledFont

		                System.Boolean boolean5 = UnityEngine.Object.op_Equality(m_DisabledFont, m_DisabledFont2) //(Object x, Object y)
		                return boolean5
		            endif
                    
		            ulong local20 = 0
		            return local20


