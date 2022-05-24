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
            
		    goto INSN_1847C3FF1
            
		    local5 += 1

		    if (iEnumerator == 0)
                goto INSN_1847C3FA7
            endif

		    INSN_1847C3FA7:

		    if (constant24 != 0)
                goto INSN_1847C3FF7
            endif

		    if (local5 == 0)
                goto INSN_1847C3FC2
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1847C3FC2:
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()

		INSN_1847C3FF1:
		throw new System.NullReferenceException()

		INSN_1847C3FF7:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingHideInPreviewComponent
	System.Void .ctor()

		base..ctor()
		return


