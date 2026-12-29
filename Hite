package com.boxexpvp.client;

import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientTickEvents;
import net.fabricmc.fabric.api.client.keybinding.v1.KeyBindingHelper;
import net.minecraft.client.option.KeyBinding;
import net.minecraft.client.util.InputUtil;
import org.lwjgl.glfw.GLFW;

public class BoxexPvpClient implements ClientModInitializer {

    public static boolean aimPractice = false;
    public static boolean reachPractice = false;

    public static double aimSensitivity = 35.0;
    public static double reachDisplay = 3.0;

    private KeyBinding openMenu;

    @Override
    public void onInitializeClient() {

        openMenu = KeyBindingHelper.registerKeyBinding(
            new KeyBinding(
                "key.boxexpvp.open_menu",
                InputUtil.Type.KEYSYM,
                GLFW.GLFW_KEY_RIGHT_SHIFT,
                "category.boxexpvp"
            )
        );

        ClientTickEvents.END_CLIENT_TICK.register(client -> {
            while (openMenu.wasPressed()) {
                if (client.currentScreen == null) {
                    client.setScreen(new BoxexMenuScreen());
                }
            }
        });
    }
}
