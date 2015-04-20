Welcome to the TouchMenu wiki!

TouchMenu is a visual menu component originally created in January 2010 to be used as the "main menu" for a tablet application.

Due to problems with touch events at the time the touch part broke and the original idea behind the component was lost. With this recent update to Vaadin 7 we now have again a functional component with touch support.

Also with the new version the buttons are no longer size constrained and are their own components.
Button clicks are now handled as Listeners that can be directly attached to the button, or listened to all menu button events through the TouchMenu component.

Also theming should be simpler as the demo theme demonstrates:

    .touch-menu-button {
      color: whitesmoke;
      font-weight: bold;
      text-shadow: 3px 3px 2px black;
      background-image: url(images/TouchButton-50x50.png);
      background-repeat: no-repeat;
      background-position: center;
      &.hundred {
        background-image: url(images/TouchButton-100x100.png);
        &.position img.v-icon {
          position: relative;
          top: 13px;
        }
      }
    }