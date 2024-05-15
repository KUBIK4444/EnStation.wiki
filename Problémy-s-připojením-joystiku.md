Arduino nerozpozná zařízení samo. Pokud jste joystick připojili během hraní, buď napište do sériového monitoru příkaz 'connect', nebo stiskněte několikrát tlačítko RIGHT v menu, až se dostanete na stránku připojení gamepadu. Potom zmáčkněte tlačítko UP a joystick by se měl připojit. Vše uvidíte na displeji.

***
Pokud se vám stále nedaří joystick připojit, zkontrolujte, zda se připojen pin A11. I když bude zapojený jen tento pin, Arduino připojené zařízení rozpozná.

***
Po úspěšném připojení / rozpoznání joysticku Arduinem se na nepájivém poli rozsvítí zeleně LED dioda. Pokud nesvítí a je správně zapojená, Arduino joystick nerozpoznalo. To můžete zkontrolovat, pokud v menu několikrát stisknete tlačítko RIGHT, než najdete hodnotu JST, ta musí být '0', pokud není joystick rozpoznán, nebo '1', pokud je rozpoznán hrou.