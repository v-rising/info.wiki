Type: Sync_Transform


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Sync_Transform
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		if (this.Translation != False)

		    syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)
		endif
        

		if (this.Rotation == False)
            goto INSN_182C25DDE
        endif

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)

		INSN_182C25DDE:

		if (this.Scale == False)
            goto INSN_182C25DFB
        endif

		syncedCollection.Include<Unity.Transforms.Scale>(this) //(StunlockBehaviour componentSource)

		INSN_182C25DFB:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Sync_Transform
	System.Void .ctor()

		base..ctor()
		return


