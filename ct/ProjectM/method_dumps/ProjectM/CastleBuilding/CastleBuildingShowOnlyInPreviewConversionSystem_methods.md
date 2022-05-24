Type: CastleBuildingShowOnlyInPreviewConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingShowOnlyInPreviewConversionSystem
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__0_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.CastleBuilding.CastleBuildingShowOnlyInPreviewComponent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingShowOnlyInPreviewConversionSystem
	System.Void AddComponentRecursively(UnityEngine.Transform transform)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		  = entities.
		  = entities.

		System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		if (iEnumerator == 0)
            goto INSN_181E00F59
        endif

		if (local3 < local10)
		    local3 += local3

		    if (local3 == local10)
                goto INSN_181E00F42
            endif
		    local3 += 1
		endif
        
		  = local3.

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager
		ulong local14 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.CastleBuilding.CastleBuildingShowOnlyInPreview>(local3, local14) //(Entity entity, T componentData)
		endwhile
    
		goto INSN_181E00FEB
    
		local3 += local3
		boolean += constant16

		INSN_181E00F59:
		ulong local17 = 0

		if (iEnumerator == 0)
        goto INSN_181E00F98
    endif

		INSN_181E00F98:

		if (local16 != 0)
        goto INSN_181E00FF1
    endif

		System.Int32 childCount = .childCount

		if (local17 >= childCount)
        goto INSN_181E00FD3
    endif

		UnityEngine.Transform child = .GetChild(local17) //(Int32 index)

		.AddComponentRecursively(child) //(Transform transform)
		local17 += 1

		INSN_181E00FD3:
		return

		INSN_181E00FEB:
		throw new System.NullReferenceException()

		INSN_181E00FF1:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingShowOnlyInPreviewConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingShowOnlyInPreviewConversionSystem
	System.Void <OnUpdate>b__0_0(ProjectM.CastleBuilding.CastleBuildingShowOnlyInPreviewComponent component)

		UnityEngine.Transform transform = component.transform

		this.AddComponentRecursively(transform) //(Transform transform)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingShowOnlyInPreviewConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


