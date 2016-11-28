Welcome to the Coding-Class-Project wiki!
-NewBehaviour/Character Control Code
using UnityEngine;
using System.Collections;

public class NewBehaviourScript : MonoBehaviour {

	// Use this for initialization

	void Update () {
		if (Input.GetKeyDown(KeyCode.D))
		{
			MoveRight();
		}
		if (Input.GetKeyDown(KeyCode.A))
		{
			MoveLeft();
		}
		if (Input.GetKeyDown(KeyCode.W))
		{
			MoveUp();
		}
		if (Input.GetKeyDown(KeyCode.S))
		{
			MoveDown();
		}
	}
		
	void MoveRight()
	{
		Move(new Vector3(2, 0, 0));
	}
	void MoveLeft()
	{
		Move(new Vector3(-2, 0, 0));
	}
	void MoveUp()
	{
		Move(new Vector3(0, 2, 0));
	}
	void MoveDown()
	{
		Move (new Vector3 (0, -2, 0));
	}


	public bool WillHitWall(Vector3 moveDir){
		Vector3 point = transform.position + moveDir;
		Collider2D hitThing = Physics2D.OverlapPoint(point);
		if (hitThing != null) {
			return true;
		} else {
			return false;
		}

	}


	void Move(Vector3 direction){
		if (!WillHitWall (direction)) {
			transform.position = transform.position + direction;
		}

	}
    // Update is called once per frame
 
}
