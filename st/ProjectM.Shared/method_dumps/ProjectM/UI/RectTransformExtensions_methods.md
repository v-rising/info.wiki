Type: RectTransformExtensions


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RectTransformExtensions
	static System.Void SetAnchor(UnityEngine.RectTransform source, ProjectM.UI.AnchorPreset align, System.Single offsetX, System.Single offsetY)

		if (align != 0)

		    if ( <= 16)
		        align += constant3

		        source.set_anchorMin()

		        source.set_anchorMax()
		    endif
            
		endif
        
		return

		source.set_anchorMin()
		endwhile
    
		goto INSN_18120EE63
    
		endwhile

		goto INSN_18120EE63


		source.set_anchorMin()

		source.set_anchorMin()

		source.set_anchorMin()

		source.set_anchorMin()

		source.set_anchorMin()

		INSN_18120EE63:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RectTransformExtensions
	static System.Void SetPivot(UnityEngine.RectTransform source, ProjectM.UI.PivotPresets preset)

		if (preset <= 8)
		    System.Int32 local2 = preset.value__
		    preset += constant2

		    source.set_pivot()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RectTransformExtensions
	static UnityEngine.Vector3 GetAnchoredPosition(UnityEngine.RectTransform rect, ProjectM.UI.AnchorPreset align)

		if (il2cppMethodInfo <= 8)
		    il2cppMethodInfo += constant2

		    UnityEngine.Vector3 position = .position

		    UnityEngine.Vector2 sizeDelta = align.sizeDelta

		    UnityEngine.Vector3 position2 = align.position

		    UnityEngine.Vector2 sizeDelta2 = align.sizeDelta

		    UnityEngine.Vector3 position3 = align.position
		    System.Single local14 =  * 0.5
		    System.Single local15 =  * 0.5
		    System.Single single = position3.z
		    rect. = single
		    return rect

		    UnityEngine.Vector3 position4 = align.position

		    UnityEngine.Vector3 position5 = align.position

		    UnityEngine.Vector2 sizeDelta3 = align.sizeDelta

		    UnityEngine.Vector3 position6 = align.position

		    UnityEngine.Vector3 position7 = align.position

		    UnityEngine.Vector2 sizeDelta4 = align.sizeDelta

		    UnityEngine.Vector3 position8 = align.position

		    UnityEngine.Vector2 sizeDelta5 = align.sizeDelta

		    UnityEngine.Vector3 position9 = align.position
		    System.Single local39 =  * 0.5

		    UnityEngine.Vector3 position10 = align.position

		    UnityEngine.Vector2 sizeDelta6 = align.sizeDelta

		    UnityEngine.Vector3 position11 = align.position

		    UnityEngine.Vector3 position12 = align.position
		    System.Single local50 = local14 * 0.5
		endif
        

		UnityEngine.Vector3 position13 = rect.position

		UnityEngine.Vector3 position14 = rect.position

		UnityEngine.Vector2 sizeDelta7 = align.sizeDelta

		UnityEngine.Vector3 position15 = align.position

		UnityEngine.Vector3 position16 = align.position
		System.Single local64 =  * 0.5

		UnityEngine.Vector3 position17 = align.position

		UnityEngine.Vector2 sizeDelta8 = align.sizeDelta

		UnityEngine.Vector3 position18 = align.position

		UnityEngine.Vector2 sizeDelta9 = align.sizeDelta

		UnityEngine.Vector3 position19 = align.position
		System.Single local77 = local64 * 0.5
		System.Single local78 =  * 0.5

		UnityEngine.Vector3 position20 = align.position

		UnityEngine.Vector3 position21 = align.position

		UnityEngine.Vector2 sizeDelta10 = align.sizeDelta

		UnityEngine.Vector3 position22 = align.position
		System.Single local89 = local78 * 0.5

		UnityEngine.Vector3 position23 = align.position

		UnityEngine.Vector2 sizeDelta11 = align.sizeDelta

		UnityEngine.Vector3 position24 = align.position

		UnityEngine.Vector2 sizeDelta12 = align.sizeDelta

		UnityEngine.Vector3 position25 = align.position
		System.Single local102 = local77 * 0.5
		System.Single local103 = local89 * 0.5
		throw new System.NullReferenceException()


