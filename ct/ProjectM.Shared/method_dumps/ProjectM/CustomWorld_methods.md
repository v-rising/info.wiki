Type: CustomWorld


	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorld
	System.Void .ctor(Unity.Entities.World world, Unity.Entities.World parentWorld)

		base..ctor()
		this.ParentWorld = parentWorld
		this.World = world
		System.Collections.Generic.List`1<ProjectM.CustomWorld/ParentedSystem> list = new System.Collections.Generic.List`1<ProjectM.CustomWorld/ParentedSystem>()

		list..ctor()
		this._ParentedSystems = list



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorld
	System.Void AddTickedSystem(Unity.Entities.ComponentSystemGroup parentTickGroup, Unity.Entities.ComponentSystemBase tickedSystem)
		System.Collections.Generic.List`1<ProjectM.CustomWorld/ParentedSystem> _ParentedSystems = this._ParentedSystems

		_ParentedSystems.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorld
	System.Void UnhookWorld()
		. = 18446744073709551614
		ulong local1 = 0

		if (this._ParentedSystems != local1)
		    Unity.Entities.World world = this.World

		    if (world != 0)

		        System.Boolean isCreated = world.IsCreated

		        if (isCreated != False)
		            Unity.Entities.World parentWorld = this.ParentWorld

		            if (parentWorld != 0)

		                System.Boolean isCreated2 = parentWorld.IsCreated

		                if (isCreated2 != False)
		                    System.Collections.Generic.List`1<ProjectM.CustomWorld/ParentedSystem> _ParentedSystems = this._ParentedSystems

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		                    T current = enumerator.current

		                    System.Boolean boolean = .MoveNext()

		                    System.Type type = .GetType()
		                    System.Int32 36 = 36

		                    System.Reflection.PropertyInfo property = type.GetProperty("Created", 36) //(String name, BindingFlags bindingAttr)
		                    ulong local19 = 0

		                    System.Boolean boolean2 = System.Reflection.PropertyInfo.op_Equality(property, local19) //(PropertyInfo left, PropertyInfo right)

		                    if (boolean2 == False)

		                        System.Object value = property.GetValue()

		                        current.RemoveSystemFromUpdateList()
		                    endif
                            

		                    UnityEngine.Debug.LogError("The internal ComponentSystemGroup.Created-property seems missing. Have we updated Entities-version and did they remove it?") //(Object message)

		                    .Dispose()

		                    if (local25 != 0)
                                goto INSN_182D3079E
                            endif
		                endif
                        
		                return
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()

		                INSN_182D3079E:



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomWorld
	System.Void Dispose()

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)
		    throw new System.MissingMethodException()
		endif
        

		this.UnhookWorld()
		Unity.Entities.World world = this.World

		if (world == 0)
            goto INSN_182D3050A
        endif

		System.Boolean isCreated2 = world.IsCreated

		if (isCreated2 == False)
            goto INSN_182D3050A
        endif
		Unity.Entities.World world2 = this.World

		world2.Dispose()

		INSN_182D3050A:
		return
		throw new System.NullReferenceException()


