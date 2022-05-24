Type: ProjectileVisualDebugger


	Generated Pseudocode:

	Declaring Type: ProjectileVisualDebugger
	System.Void Update()
		UnityEngine.Transform moveTransform = this.MoveTransform
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(moveTransform, local3) //(Object x, Object y)

		if (boolean == False)
		    System.Boolean _WasActive = this._WasActive

		    if (this.IsActive != False)

		        if (_WasActive == False)
		            UnityEngine.Transform moveTransform2 = this.MoveTransform

		            UnityEngine.Vector3 position = moveTransform.position
		            System.Single single = position.z
		            this._OriginalPosition.z = single
		            this._WasActive = True
		        endif
                

		        if (this.UseWorldZero == False)
                    goto INSN_182050EEA
                endif

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		        INSN_182050EEA:
		        ProjectileVisualDebugger/MovementType movement = this.Movement

		        if (movement != 1)
                    goto INSN_182051017
                endif
		        UnityEngine.Transform moveTransform3 = this.MoveTransform

		        UnityEngine.Vector3 normalized = moveTransform.normalized

		        moveTransform3.Translate()
		        UnityEngine.Transform moveTransform4 = this.MoveTransform

		        UnityEngine.Transform transform = moveTransform4.transform

		        UnityEngine.Vector3 position2 = moveTransform4.position
		        System.Single single2 = position2.z

		        System.Single single3 = UnityEngine.Vector3.Distance()

		        if (single3 <= this.Distance)
                    goto INSN_1820510F6
                endif
		        UnityEngine.Transform moveTransform5 = this.MoveTransform

		        moveTransform5.set_position()

		        INSN_182051017:

		        if (single2 != 2.802596928649634E-45)
                    goto INSN_1820510F6
                endif
		        ulong local32 = 0
		        UnityEngine.Transform moveTransform6 = this.MoveTransform

		        System.Single time = UnityEngine.Time.time
		        System.Single distance = this.Distance
		        time = local35

		        System.Single single4 = UnityEngine.Mathf.PingPong(time, distance) //(Single t, Single length)

		        moveTransform6.set_position()
		    else

		        if (_WasActive != False)

		            if (this.UseWorldZero != False)
		                UnityEngine.Transform moveTransform7 = this.MoveTransform
		                ulong local41 = 0

		                UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		                moveTransform7.position = local41
		            endif
                    
		            this._WasActive = False
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectileVisualDebugger
	System.Void .ctor()
		this.Direction.z = local3
		this.Distance = 1
		this.Speed = 1

		base..ctor()
		return


