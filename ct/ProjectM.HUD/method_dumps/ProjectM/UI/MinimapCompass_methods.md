Type: MinimapCompass


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MinimapCompass
	System.Void Refresh(UnityEngine.Quaternion rotation)
		UnityEngine.RectTransform rectTransform = this.RectTransform

		UnityEngine.Quaternion localRotation = .localRotation

		System.Boolean boolean = UnityEngine.Quaternion.op_Inequality()

		if (boolean != False)
		    UnityEngine.RectTransform rectTransform2 = this.RectTransform

		    rectTransform2.set_localRotation()
		endif
        
		UnityEngine.RectTransform[] markers = this.Markers
		ulong local13 = 0

		while (local13 < markers.Length)
		    UnityEngine.RectTransform rectTransform3 = markers[local13]

		    UnityEngine.Quaternion rotation = .rotation

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    System.Boolean boolean2 = UnityEngine.Quaternion.op_Inequality()

		    if (boolean2 != False)
		        UnityEngine.RectTransform[] markers2 = this.Markers
		        UnityEngine.RectTransform rectTransform4 = markers2[local13]

		        UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity

		        rectTransform4.set_rotation()
		    endif
            
		    UnityEngine.RectTransform[] markers3 = this.Markers
		    local13 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MinimapCompass
	System.Void .ctor()

		base..ctor()
		return


