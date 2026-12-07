# GDIM 31 Final: 3D
## Devlogs
### Milestone 1
When making the jump functions, I wrote:

private void OnCollisionEnter(Collision collision)
{
    if (collision.gameObject.CompareTag("Ground"))
    {
        _isGrounded = true;
    }
}

// In Update

if (Input.GetKeyDown(KeyCode.Space) && _isGrounded)
{
    _playerRigidbody.AddForce(Vector3.up * _jump, ForceMode.Impulse);
}

But I find that after the player jumped, they can jump again before landed. After I read the code many times, I finally noticed that I never change the _isGrounded to false. After reading the API, I find the method called OnCollisionExit(), which is called when something leaves the collusion. So, I wrote CompareTag and change the value of _isGrounded in this method. Then the jump function works correctly.

### Milestone 2
TODO.

## Playtesting Reports
### Milestone 1
#### Report 1

I think the animation of objects popping out from within the bubble could be improved; it's not very intuitive. From the player's perspective, it looks as though the objects are falling from the sky.

#### Report 2

When a bubble collides with a house, all its contents are released at once. It is recommended to set an interval for dropping items to control the item dropped once and prevent all items from being dispensed simultaneously.

### Milestone 2
#### Report 1

I think everything is fine overall, but it seems the background music isn't playing normally.

#### Report 2

After the game ends, the characters start rotating. I don't know if this is intentional or unintentional. If it's unintentional, it should be a bug, and you can check the code related to mouse movement.

## Open-Source Assets
- [Ground textures and skybox](https://assetstore.unity.com/packages/3d/environments/landscapes/mountain-stylized-fantasy-environment-307488)
- [Quirky animals and animations](https://assetstore.unity.com/packages/3d/characters/animals/quirky-series-free-animals-pack-178235)
- [Building and RPG objects](https://assetstore.unity.com/packages/3d/environments/landscapes/rpg-poly-pack-lite-148410)
- [Dust cloud texture](https://assetstore.unity.com/packages/vfx/particles/fire-explosions/free-stylized-smoke-effects-pack-226406)
- [Sound effects](https://assetstore.unity.com/packages/audio/sound-fx/rpg-essentials-sound-effects-free-227708)
- [Jazz music](https://freesound.org/people/Mrthenoronha/sounds/518918/)
