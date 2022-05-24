Type: SimpleStunSelectable


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunSelectable
	System.Void .ctor()
		ulong local1 = 0
		ProjectM.UI.ButtonTarget[] local2 = new ProjectM.UI.ButtonTarget[local1]
		this.TargetSettings = local2

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunSelectable
	System.Boolean get_ForceHilight()
		System.Boolean _ForceHilight = this._ForceHilight
		return _ForceHilight



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunSelectable
	System.Void set_ForceHilight(System.Boolean value)
		this._ForceHilight = value

		UnityEngine.UI.Selectable/SelectionState currentSelectionState = base.currentSelectionState
		System.Int32 local4 = currentSelectionState.value__

		MagicaCloth.Define/Error error = base.VerifyData()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunSelectable
	System.Void InitInstantHighlight()

		MagicaCloth.Define/Error error = base.VerifyData()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunSelectable
	System.Void DoStateTransition(UnityEngine.UI.Selectable/SelectionState state, System.Boolean instant)
		System.Int32 local3 = state.value__

		UnityEngine.GameObject gameObject = base.gameObject

		System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		if (activeInHierarchy != False)
		    ProjectM.UI.ButtonTarget[] targetSettings = this.TargetSettings
		    ulong local9 = 0
		    ulong local10 = 0
		    System.Int32 1 = 1
		    System.Int32 length = targetSettings.Length

		    if (local10 < length)
		        ProjectM.UI.ButtonTarget buttonTarget = targetSettings[local9]

		        if (buttonTarget.Enabled != False)

		            if (1 != 0)

		                if (1 != 0)

		                    if (1 != 0)

		                        if (1 != 0)

		                            if (1 == 1)
		                                UnityEngine.UI.Graphic[] graphicTargets = buttonTarget.GraphicTargets
		                                ulong local14 = 0

		                                if (local14 >= graphicTargets.Length)
                                            goto INSN_1822B6195
                                        endif
		                                ProjectM.UI.Transition transition = buttonTarget.Transition
		                                UnityEngine.UI.Graphic graphic = graphicTargets[local14]

		                                if (local14 == graphicTargets.Length)
                                            goto INSN_1822B5E4C
                                        endif

		                                if (local14 != graphicTargets.Length)

		                                    if (local14 == graphicTargets.Length)
                                                goto INSN_1822B5E7D
                                            endif

		                                    if (transition != 1)
                                                goto INSN_1822B5E7D
                                            endif
		                                    TMPro.TMP_FontAsset m_DisabledFont = buttonTarget.FontState.m_DisabledFont

		                                    this.DoFontSwap(local14, m_DisabledFont) //(TMP_Text text, TMP_FontAsset newFont)
		                                    local14 += 1
		                                endwhile
                                        
		                                goto INSN_1822B622B
                                        
		                                UnityEngine.Sprite m_DisabledSprite = buttonTarget.SpriteState.m_DisabledSprite

		                                this.DoSpriteSwap(local14, m_DisabledSprite) //(Image image, Sprite newSprite)
		                                local14 += 1

		                                INSN_1822B5E4C:
		                                System.Single m_FadeDuration = buttonTarget.Colors.m_FadeDuration
		                                UnityEngine.Color m_DisabledColor = buttonTarget.Colors.m_DisabledColor
		                                System.Single local24 = m_FadeDuration * buttonTarget.Colors.m_ColorMultiplier

		                                this.StartColorTween()

		                                INSN_1822B5E7D:
		                                local14 += 1
		                            endif
                                    
		                            UnityEngine.UI.Graphic[] graphicTargets2 = buttonTarget.GraphicTargets
		                            ulong local26 = 0

		                            if (local26 >= graphicTargets2.Length)
                                        goto INSN_1822B6195
                                    endif
		                            ProjectM.UI.Transition transition2 = buttonTarget.Transition
		                            UnityEngine.UI.Graphic graphic2 = graphicTargets2[local26]

		                            if (local26 == graphicTargets2.Length)
                                        goto INSN_1822B5F18
                                    endif

		                            if (local26 != graphicTargets2.Length)

		                                if (local26 == graphicTargets2.Length)
                                            goto INSN_1822B5F49
                                        endif

		                                if (transition2 != 1)
                                            goto INSN_1822B5F49
                                        endif
		                                TMPro.TMP_FontAsset m_SelectedFont = buttonTarget.FontState.m_SelectedFont

		                                this.DoFontSwap(local26, m_SelectedFont) //(TMP_Text text, TMP_FontAsset newFont)
		                                local26 += 1
		                            endwhile
                                    
		                            goto INSN_1822B622B
                                    
		                            UnityEngine.Sprite m_SelectedSprite = buttonTarget.SpriteState.m_SelectedSprite

		                            this.DoSpriteSwap(local26, m_SelectedSprite) //(Image image, Sprite newSprite)
		                            local26 += 1

		                            INSN_1822B5F18:
		                            System.Single m_FadeDuration2 = buttonTarget.Colors.m_FadeDuration
		                            UnityEngine.Color m_SelectedColor = buttonTarget.Colors.m_SelectedColor
		                            System.Single local36 = m_FadeDuration2 * buttonTarget.Colors.m_ColorMultiplier

		                            this.StartColorTween()

		                            INSN_1822B5F49:
		                            local26 += 1
		                        endif
                                
		                        UnityEngine.UI.Graphic[] graphicTargets3 = buttonTarget.GraphicTargets
		                        ulong local38 = 0

		                        if (local38 >= graphicTargets3.Length)
                                    goto INSN_1822B6195
                                endif
		                        ProjectM.UI.Transition transition3 = buttonTarget.Transition
		                        UnityEngine.UI.Graphic graphic3 = graphicTargets3[local38]

		                        if (local38 == graphicTargets3.Length)
                                    goto INSN_1822B5FDE
                                endif

		                        if (local38 != graphicTargets3.Length)

		                            if (local38 == graphicTargets3.Length)
                                        goto INSN_1822B600F
                                    endif

		                            if (transition3 != 1)
                                        goto INSN_1822B600F
                                    endif
		                            TMPro.TMP_FontAsset m_PressedFont = buttonTarget.FontState.m_PressedFont

		                            this.DoFontSwap(local38, m_PressedFont) //(TMP_Text text, TMP_FontAsset newFont)
		                            local38 += 1
		                        endwhile
                                
		                        goto INSN_1822B622B
                                
		                        UnityEngine.Sprite m_PressedSprite = buttonTarget.SpriteState.m_PressedSprite

		                        this.DoSpriteSwap(local38, m_PressedSprite) //(Image image, Sprite newSprite)
		                        local38 += 1

		                        INSN_1822B5FDE:
		                        System.Single m_FadeDuration3 = buttonTarget.Colors.m_FadeDuration
		                        UnityEngine.Color m_PressedColor = buttonTarget.Colors.m_PressedColor
		                        System.Single local48 = m_FadeDuration3 * buttonTarget.Colors.m_ColorMultiplier

		                        this.StartColorTween()

		                        INSN_1822B600F:
		                        local38 += 1
		                    endif
                            
		                    UnityEngine.UI.Graphic[] graphicTargets4 = buttonTarget.GraphicTargets
		                    ulong local50 = 0

		                    if (local50 >= graphicTargets4.Length)
                                goto INSN_1822B6195
                            endif
		                    ProjectM.UI.Transition transition4 = buttonTarget.Transition
		                    UnityEngine.UI.Graphic graphic4 = graphicTargets4[local50]

		                    if (local50 == graphicTargets4.Length)
                                goto INSN_1822B609E
                            endif

		                    if (local50 != graphicTargets4.Length)

		                        if (local50 == graphicTargets4.Length)
                                    goto INSN_1822B60CF
                                endif

		                        if (transition4 != 1)
                                    goto INSN_1822B60CF
                                endif
		                        TMPro.TMP_FontAsset m_HighlightedFont = buttonTarget.FontState.m_HighlightedFont

		                        this.DoFontSwap(local50, m_HighlightedFont) //(TMP_Text text, TMP_FontAsset newFont)
		                        local50 += 1
		                    endwhile
                            
		                    goto INSN_1822B622B
                            

		                    this.DoSpriteSwap()
		                    local50 += 1

		                    INSN_1822B609E:
		                    System.Single m_FadeDuration4 = buttonTarget.Colors.m_FadeDuration
		                    UnityEngine.Color m_HighlightedColor = buttonTarget.Colors.m_HighlightedColor
		                    System.Single local60 = m_FadeDuration4 * buttonTarget.Colors.m_ColorMultiplier

		                    this.StartColorTween()

		                    INSN_1822B60CF:
		                    local50 += 1
		                endif
                        
		                UnityEngine.UI.Graphic[] graphicTargets5 = buttonTarget.GraphicTargets
		                ulong local62 = 0

		                if (local62 >= graphicTargets5.Length)
                            goto INSN_1822B6195
                        endif
		                ProjectM.UI.Transition transition5 = buttonTarget.Transition
		                UnityEngine.UI.Graphic graphic5 = graphicTargets5[local62]

		                if (local62 == graphicTargets5.Length)
                            goto INSN_1822B615D
                        endif

		                if (local62 != graphicTargets5.Length)

		                    if (local62 == graphicTargets5.Length)
                                goto INSN_1822B618E
                            endif

		                    if (transition5 != 1)
                                goto INSN_1822B618E
                            endif

		                    this.DoFontSwap()
		                    local62 += 1
		                endwhile
                        
		                goto INSN_1822B622B
                        
		                ulong local68 = 0

		                this.DoSpriteSwap(local62, local68) //(Image image, Sprite newSprite)
		                local62 += 1

		                INSN_1822B615D:
		                System.Single m_FadeDuration5 = buttonTarget.Colors.m_FadeDuration
		                UnityEngine.UI.ColorBlock colors = buttonTarget.Colors
		                System.Single local72 = m_FadeDuration5 * buttonTarget.Colors.m_ColorMultiplier

		                this.StartColorTween()

		                INSN_1822B618E:
		                local62 += 1

		                INSN_1822B6195:
		            endif
                    
		            local9 += 1
		        endif
                
		        return
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunSelectable
	System.Void DoFontSwap(TMPro.TMP_Text text, TMPro.TMP_FontAsset newFont)

		if (constant1 == 0)
		endif
        
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(text, local4) //(Object x, Object y)

		if (boolean != False)
            goto INSN_1822B5C1D
        endif
		ulong local7 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(newFont, local7) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_1822B5C1D
        endif

		text.font = newFont

		INSN_1822B5C1D:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunSelectable
	System.Void StartColorTween(UnityEngine.UI.Graphic graphic, UnityEngine.Color targetColor, System.Single fadeDuration, System.Boolean instant)
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(graphic, local6) //(Object x, Object y)

		if (boolean == False)

		    if ( != boolean)
		    endif
            

		    graphic.CrossFadeColor()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunSelectable
	System.Void DoSpriteSwap(UnityEngine.UI.Image image, UnityEngine.Sprite newSprite)
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(image, local4) //(Object x, Object y)

		if (boolean == False)

		    image.overrideSprite = newSprite
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunSelectable
	System.Void TriggerAnimation(System.String triggerName)


