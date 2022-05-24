Type: BloodOrbComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodOrbComponent
	UnityEngine.RectTransform get_Rect()

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
		    UnityEngine.UI.Image bloodFillImage = this.BloodFillImage

		    UnityEngine.RectTransform component = bloodFillImage.GetComponent<UnityEngine.RectTransform>()
		    this._Rect = component
		    return component
		endif
        
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodOrbComponent
	System.Void OnDisable()
		this.IsHovered = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodOrbComponent
	System.Void OnPointerEnter()
		this.IsHovered = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodOrbComponent
	System.Void OnPointerExit()
		this.IsHovered = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodOrbComponent
	System.Void Awake()
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.BloodQualityMaterial> bloodQualityMaterials = this.BloodQualityMaterials
		System.Int32 32 = 32

		while (local2 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<ProjectM.BloodQualityMaterial> bloodQualityMaterials2 = this.BloodQualityMaterials
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    UnityEngine.Material material = new UnityEngine.Material()

		    material..ctor()
		    System.Collections.Generic.List`1<ProjectM.BloodQualityMaterial> bloodQualityMaterials3 = this.BloodQualityMaterials

		    bloodQualityMaterials3.set_Item()
		    System.Collections.Generic.List`1<ProjectM.BloodQualityMaterial> bloodQualityMaterials4 = this.BloodQualityMaterials
		    local2 += 1
		     += 16
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodOrbComponent
	UnityEngine.Material GetBloodQualityMaterial(System.Single bloodQuality)
		System.Collections.Generic.List`1<ProjectM.BloodQualityMaterial> bloodQualityMaterials = this.BloodQualityMaterials
		ulong local3 = 0
		System.Int32 32 = 32

		while (local3 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<ProjectM.BloodQualityMaterial> bloodQualityMaterials2 = this.BloodQualityMaterials

		    if ( < bloodQuality)
		        local3 += 1
		         += 16
		    endwhile
            
		    goto INSN_181CB7226
            
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = bloodQualityMaterials2._items
		    local3 += 2
		    local3 += local3
		    return _items

		    INSN_181CB7226:
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T local10 = _items[0]
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodOrbComponent
	System.Void .ctor()
		this.BloodOrbChangeSpeed = 10

		base..ctor()
		return


