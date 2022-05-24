Type: CalculateManualChangesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem/CalculateManualChangesJob
	System.Void Execute()
		ulong local1 = 0

		System.Boolean boolean = this.TryDequeue(local1) //(T& item)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent(local1) //(Entity entity)

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent(local1) //(Entity entity)

		        if (boolean3 != False)

		            T item = .Item
		              = .
		              = .
		              = .

		            ProjectM.TileData item2 = .Item

		            ProjectM.TileBlob value = .Value
		            ProjectM.TileType tileTypes = value.TileTypes

		            ProjectM.TileBlob value2 = .Value

		            ProjectM.TileData item3 = .Item
		              = item3.

		            ProjectM.TileBlob value3 = .Value

		            ProjectM.TileData item4 = .Item

		            ProjectM.BoundsMinMax boundsMinMax = .Offset()

		            if (local1 != 1)

		                if (local1 == 2)
		                endif
                        

		                if (tileTypes != constant39)

		                    T item5 = .Item

		                    .Enqueue()
		                endif
                        

		                if (local1 > 1)
                            goto INSN_181E7C1F8
                        endif

		                .set_Item()

		                .set_Item()

		                if (tileTypes == constant50)
                            goto INSN_181E7C1F8
                        endif

		                .Enqueue(local1) //(T value)
		            else

		                System.String string = System.String.Format("Missing tile data for entity: {0}, {1}", local22, local23) //(String format, Object arg0, Object arg1)

		                UnityEngine.Debug.LogError(string) //(Object message)
		            endif
                    

		            System.Boolean boolean4 = this.TryDequeue(local1) //(T& item)

		            if (boolean4 == False)
		            endif
                    
		            return


