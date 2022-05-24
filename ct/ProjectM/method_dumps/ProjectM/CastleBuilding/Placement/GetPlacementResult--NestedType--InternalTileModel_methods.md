Type: InternalTileModel


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModel
	System.String ToString()
		System.Object[] local1 = new System.Object[9]

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_1819626A5
            endif
		endif
        
		local1[0] = local1
		Unity.Entities.Entity existingEntity = this.ExistingEntity

		if (existingEntity == 0)
            goto INSN_18196240E
        endif

		if (existingEntity == 0)
            goto INSN_1819626C5
        endif

		INSN_18196240E:
		local1[1] = existingEntity
		  = this.

		if (existingEntity == 0)
            goto INSN_18196246A
        endif

		if (existingEntity == 0)
            goto INSN_1819626E5
        endif

		INSN_18196246A:
		local1[2] = existingEntity
		Unity.Transforms.Rotation oldRotation = this.OldRotation

		if (existingEntity == 0)
            goto INSN_1819624BD
        endif

		if (existingEntity == 0)
            goto INSN_181962705
        endif

		INSN_1819624BD:
		local1[3] = existingEntity
		  = this.

		if (existingEntity == 0)
            goto INSN_181962519
        endif

		if (existingEntity == 0)
            goto INSN_181962725
        endif

		INSN_181962519:
		local1[4] = existingEntity
		Unity.Transforms.Rotation newRotation = this.NewRotation

		if (existingEntity == 0)
            goto INSN_18196256C
        endif

		if (existingEntity == 0)
            goto INSN_181962745
        endif

		INSN_18196256C:
		local1[5] = existingEntity

		if (constant56 == 0)
            goto INSN_1819625BE
        endif

		if (constant56 == 0)
            goto INSN_181962765
        endif

		INSN_1819625BE:
		local1[6] = constant56
		System.Int32 index = this.Index

		if (index == 0)
            goto INSN_181962615
        endif

		if (index == 0)
            goto INSN_181962785
        endif

		INSN_181962615:
		local1[7] = index
		ProjectM.CastleBuilding.Placement.GetPlacementResult/InternalTileModelSource source = this.Source

		if (source == 0)
            goto INSN_18196266C
        endif

		if (source == 0)
            goto INSN_1819627A5
        endif

		INSN_18196266C:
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

		INSN_1819626A5:

		INSN_1819626C5:

		INSN_1819626E5:

		INSN_181962705:

		INSN_181962725:

		INSN_181962745:

		INSN_181962765:

		INSN_181962785:

		INSN_1819627A5:


