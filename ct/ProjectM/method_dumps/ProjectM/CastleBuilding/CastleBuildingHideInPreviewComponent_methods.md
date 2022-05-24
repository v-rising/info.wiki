Type: CastleBuildingHideInPreviewComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingHideInPreviewComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		UnityEngine.Transform[] componentsInChildren = base.GetComponentsInChildren<UnityEngine.Transform>(True) //(Boolean includeInactive)

		if (local5 < componentsInChildren.Length)
		    UnityEngine.Transform transform = componentsInChildren[local5]

		    Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		      = entities.
		      = entities.

		    System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		    if (iEnumerator != 0)

		        System.Boolean boolean = .AddComponentData<ProjectM.CastleBuilding.CastleBuildingHideInPreview>()
		    endwhile
            
		    goto INSN_181E00D81
            
		    local5 += 1

		    if (iEnumerator == 0)
                goto INSN_181E00D37
            endif

		    INSN_181E00D37:

		    if (constant24 != 0)
                goto INSN_181E00D87
            endif

		    if (local5 == 0)
                goto INSN_181E00D52
            endif
		    System.Int32 -1 = 4294967295

		    INSN_181E00D52:
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()

		INSN_181E00D81:
		throw new System.NullReferenceException()

		INSN_181E00D87:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingHideInPreviewComponent
	System.Void .ctor()

		base..ctor()
		return


