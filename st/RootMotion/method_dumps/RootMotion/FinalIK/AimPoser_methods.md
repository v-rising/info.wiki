Type: AimPoser


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimPoser
	RootMotion.FinalIK.AimPoser/Pose GetPose(UnityEngine.Vector3 localDirection)
		RootMotion.FinalIK.AimPoser/Pose[] poses = this.poses

		if (poses.Length != 0)
		    ulong local3 = 0
		    System.Int32 length = poses.Length

		    if (local3 < length)
		        RootMotion.FinalIK.AimPoser/Pose pose = poses[local3]
		        System.Single single = localDirection.z

		        System.Boolean isInDirection = pose.IsInDirection()
		        RootMotion.FinalIK.AimPoser/Pose[] poses2 = this.poses

		        if (isInDirection == False)
		            local3 += 1
		        endif
                
		        RootMotion.FinalIK.AimPoser/Pose pose2 = poses2[local3]
		        return pose2
		    endif
            
		    System.Int32 length2 = poses.Length
		    System.Int32 local12 = length2 - 1
		    RootMotion.FinalIK.AimPoser/Pose pose3 = poses[local12]
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimPoser
	System.Void SetPoseActive(RootMotion.FinalIK.AimPoser/Pose pose)
		RootMotion.FinalIK.AimPoser/Pose[] poses = this.poses
		ulong local3 = 0

		while (local3 < poses.Length)
		    RootMotion.FinalIK.AimPoser/Pose pose = poses[local3]

		    if (pose == pose)
		    else
		        ulong local6 = 0
		    endif
            
		    local3 += 1
		    pose.angleBuffer = local6
		    RootMotion.FinalIK.AimPoser/Pose[] poses2 = this.poses
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimPoser
	System.Void .ctor()
		this.angleBuffer = 5
		ulong local1 = 0
		RootMotion.FinalIK.AimPoser/Pose[] local2 = new RootMotion.FinalIK.AimPoser/Pose[local1]
		this.poses = local2

		base..ctor()
		return


