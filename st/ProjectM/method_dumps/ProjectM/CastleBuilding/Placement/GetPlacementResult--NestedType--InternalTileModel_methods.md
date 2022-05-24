Type: InternalTileModel


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel
	System.String ToString()
		System.Object[] local1 = new System.Object[9]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_184677825
            endif
		endif
        
		local1[0] = local1
		Unity.Entities.Entity existingEntity = this.ExistingEntity

		if (existingEntity == 0)
            goto INSN_18467758E
        endif

		if (existingEntity == 0)
            goto INSN_184677845
        endif

		INSN_18467758E:
		local1[1] = existingEntity
		  = this.

		if (existingEntity == 0)
            goto INSN_1846775EA
        endif

		if (existingEntity == 0)
            goto INSN_184677865
        endif

		INSN_1846775EA:
		local1[2] = existingEntity
		Unity.Transforms.Rotation oldRotation = this.OldRotation

		if (existingEntity == 0)
            goto INSN_18467763D
        endif

		if (existingEntity == 0)
            goto INSN_184677885
        endif

		INSN_18467763D:
		local1[3] = existingEntity
		  = this.

		if (existingEntity == 0)
            goto INSN_184677699
        endif

		if (existingEntity == 0)
            goto INSN_1846778A5
        endif

		INSN_184677699:
		local1[4] = existingEntity
		Unity.Transforms.Rotation newRotation = this.NewRotation

		if (existingEntity == 0)
            goto INSN_1846776EC
        endif

		if (existingEntity == 0)
            goto INSN_1846778C5
        endif

		INSN_1846776EC:
		local1[5] = existingEntity

		if (constant56 == 0)
            goto INSN_18467773E
        endif

		if (constant56 == 0)
            goto INSN_1846778E5
        endif

		INSN_18467773E:
		local1[6] = constant56
		System.Int32 index = this.Index

		if (index == 0)
            goto INSN_184677795
        endif

		if (index == 0)
            goto INSN_184677905
        endif

		INSN_184677795:
		local1[7] = index
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelSource source = this.Source

		if (source == 0)
            goto INSN_1846777EC
        endif

		if (source == 0)
            goto INSN_184677925
        endif

		INSN_1846777EC:
		local1[8] = source

		System.String string = System.String.Format("PrefabEntity={0}
        ExistingEntity={1}
        OldTranslation={2}
        OldRotation={3}
        NewTranslation={4}
        NewRotation={5}
        PrefabEntity={6}
        Index={7}
        Source={8}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_184677825:

		INSN_184677845:

		INSN_184677865:

		INSN_184677885:

		INSN_1846778A5:

		INSN_1846778C5:

		INSN_1846778E5:

		INSN_184677905:

		INSN_184677925:


