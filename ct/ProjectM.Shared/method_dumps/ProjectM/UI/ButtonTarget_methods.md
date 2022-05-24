Type: ButtonTarget


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ButtonTarget
	System.Void .ctor()
		this.Enabled = True
		this.Transition = 1
		UnityEngine.UI.ColorBlock defaultColorBlock = UnityEngine.UI.ColorBlock.defaultColorBlock
		this.Colors = defaultColorBlock
		  = .
		this.Colors.m_HighlightedColor = 
		  = .
		this.Colors.m_PressedColor = defaultColorBlock
		  = .
		this.Colors.m_SelectedColor = 
		  = .
		this.Colors.m_DisabledColor = defaultColorBlock
		UnityEngine.UI.AnimationTriggers animationTriggers = new UnityEngine.UI.AnimationTriggers()

		animationTriggers..ctor()
		this.AnimationTriggers = animationTriggers
		ulong local4 = 0
		UnityEngine.UI.Graphic[] local5 = new UnityEngine.UI.Graphic[local4]
		this.GraphicTargets = local5

		base..ctor()
		this.Enabled = True
		this.Transition = 1
		ulong local7 = 0
		UnityEngine.UI.ColorBlock defaultColorBlock2 = UnityEngine.UI.ColorBlock.defaultColorBlock
		this.Colors = defaultColorBlock2
		  = .
		this.Colors.m_HighlightedColor = 
		  = .
		this.Colors.m_PressedColor = defaultColorBlock2
		  = .
		this.Colors.m_SelectedColor = 
		  = .
		this.Colors.m_DisabledColor = defaultColorBlock2
		this.SpriteState = local7
		this.SpriteState.m_PressedSprite = local7
		this.SpriteState.m_SelectedSprite = local7
		this.SpriteState.m_DisabledSprite = local7
		UnityEngine.UI.AnimationTriggers animationTriggers2 = new UnityEngine.UI.AnimationTriggers()

		animationTriggers2..ctor()
		this.AnimationTriggers = animationTriggers2
		ulong local11 = 0
		this.FontState = local11
		this.FontState.m_HighlightedFont = local11
		this.FontState.m_PressedFont = local11
		this.FontState.m_SelectedFont = local11
		this.FontState.m_DisabledFont = local11
		return


