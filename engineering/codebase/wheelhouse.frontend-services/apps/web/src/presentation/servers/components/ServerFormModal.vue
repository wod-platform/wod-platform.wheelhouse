<script lang="ts">
import type { ServerOperations } from "@/application/servers";
import type { Server } from "@/domain/servers";

/** Server creation and editing; the slug is fixed once the server exists. */
export interface ServerFormModalProps {
  readonly open: boolean;
  /** The server to edit, or null to add one. */
  readonly server: Server | null;
  readonly operations: ServerOperations;
}
</script>

<script setup lang="ts">
import { computed, ref } from "vue";
import { Button } from "@wod-sdk-beta/fe/presentation/actions";
import { Alert } from "@wod-sdk-beta/fe/presentation/feedback";
import {
  Field,
  NumberInput,
  SelectPicker,
  SelectPickerContent,
  SelectPickerItem,
  SelectPickerTrigger,
  SelectPickerValue,
  TagsInput,
  TextInput,
} from "@wod-sdk-beta/fe/presentation/forms";
import {
  Modal,
  ModalBody,
  ModalContent,
  ModalFooter,
  ModalHeader,
  ModalTitle,
  ModalSize,
} from "@wod-sdk-beta/fe/presentation/overlays";
import { useFormDialogSession } from "@wod-sdk-beta/fe/forms-engine";
import { useAppForm } from "@/bootstrap/form";
import {
  serverFieldPath,
  serverFormOf,
  serverFormSchema,
  serverRequestOf,
} from "@/application/servers/ServerForms";
import { VpsProvider, VpsProviderConsoles, VpsProviderLabels } from "@/domain/servers";
import { failureReason } from "@/integration/common";
import { DeleteConfirm } from "@/presentation/common/components";

/** Edits how Wheelhouse reaches a server and how its ingress publishes sites. The SSH identity and pinned host key
 * stay files on the control host, so a new server reaches nothing until the owner places them. */
defineOptions({ name: "ServerFormModal" });
const props = defineProps<ServerFormModalProps>();
const emit = defineEmits<{ "update:open": [open: boolean] }>();
defineSlots<{}>();

const removeError = ref("");
const form = useAppForm({
  defaultValues: serverFormOf(null),
  schema: serverFormSchema,
  mapFieldPath: serverFieldPath,
  onSubmit: async (values) => {
    const body = serverRequestOf(values, !props.server);
    const result = props.server
      ? await props.operations.update(props.server.slug, body)
      : await props.operations.create(body);
    if (result.ok) emit("update:open", false);
    return result;
  },
});

/** Starts each session from the server being edited, or a Hetzner default, once the opening update has set both
 * props. */
useFormDialogSession(form, {
  open: () => props.open,
  initialValues: () => serverFormOf(props.server),
  onOpen: () => (removeError.value = ""),
});

/** The chosen provider's sign-in page, which an empty console address leaves the card opening. */
const providerConsole = computed(() => VpsProviderConsoles[form.state.values.provider]);
const consoleHelper = computed(() =>
  providerConsole.value
    ? `Empty opens ${VpsProviderLabels[form.state.values.provider]}'s sign-in page`
    : "Empty shows no console link",
);

/** Removes the server once nothing runs on it. */
async function remove(): Promise<void> {
  if (!props.server) return;
  removeError.value = "";
  const result = await props.operations.remove(props.server.slug);
  if (!result.ok) removeError.value = failureReason(result.failure);
  else emit("update:open", false);
}
</script>

<template>
  <Modal :open="open" @update:open="emit('update:open', $event)">
    <ModalContent :size="ModalSize.Lg">
      <ModalHeader>
        <ModalTitle>{{ server ? `Edit ${server.name}` : "New server" }}</ModalTitle>
      </ModalHeader>
      <form class="flex min-h-0 flex-1 flex-col" @submit="form.handleSubmit">
        <ModalBody class="flex flex-col gap-4">
          <div class="grid gap-4 sm:grid-cols-2">
            <Field
              v-if="!server"
              label="Slug"
              helper="Its SSH identity goes in ssh/<slug>/ on the control host"
              is-required
              :field="form.field('slug')"
              v-slot="{ field }"
            >
              <TextInput v-model="field.value" autocomplete="off" placeholder="hel1" @blur="field.onBlur" />
            </Field>
            <Field label="Name" is-required :field="form.field('name')" v-slot="{ field }">
              <TextInput v-model="field.value" autocomplete="off" @blur="field.onBlur" />
            </Field>
            <Field label="Provider" is-required :field="form.field('provider')" v-slot="{ field }">
              <SelectPicker
                v-model="field.value"
                ><SelectPickerTrigger aria-label="Provider"><SelectPickerValue /></SelectPickerTrigger
                ><SelectPickerContent
                  ><SelectPickerItem
                    v-for="value in Object.values(VpsProvider)"
                    :key="value"
                    :item-key="value"
                    :label="VpsProviderLabels[value]"
                /></SelectPickerContent
              ></SelectPicker>
            </Field>
            <Field label="Region" is-required :field="form.field('region')" v-slot="{ field }">
              <TextInput v-model="field.value" autocomplete="off" placeholder="hel1" @blur="field.onBlur" />
            </Field>
          </div>
          <div class="grid gap-4 sm:grid-cols-[minmax(0,1fr)_9rem_7rem]">
            <Field label="Host" is-required :field="form.field('host')" v-slot="{ field }">
              <TextInput v-model="field.value" autocomplete="off" placeholder="vps.example.net" @blur="field.onBlur" />
            </Field>
            <Field label="SSH user" is-required :field="form.field('sshUser')" v-slot="{ field }">
              <TextInput v-model="field.value" autocomplete="off" @blur="field.onBlur" />
            </Field>
            <Field label="SSH port" is-required :field="form.field('sshPort')" v-slot="{ field }">
              <NumberInput v-model="field.value" @blur="field.onBlur" />
            </Field>
          </div>
          <Field label="Console address" :helper="consoleHelper" :field="form.field('consoleUrl')" v-slot="{ field }">
            <TextInput
              v-model="field.value"
              autocomplete="off"
              inputmode="url"
              :placeholder="providerConsole ?? 'https://'"
              @blur="field.onBlur"
            />
          </Field>
          <fieldset class="flex flex-col gap-4">
            <legend class="mb-1 text-sm font-medium">Ingress</legend>
            <div class="grid gap-4 sm:grid-cols-3">
              <Field label="Scheme" :field="form.field('scheme')" v-slot="{ field }">
                <SelectPicker v-model="field.value"
                  ><SelectPickerTrigger aria-label="Scheme"><SelectPickerValue /></SelectPickerTrigger
                  ><SelectPickerContent
                    ><SelectPickerItem item-key="https" label="https" /><SelectPickerItem item-key="http" label="http"
                  /></SelectPickerContent
                ></SelectPicker>
              </Field>
              <Field label="Port" :field="form.field('port')" v-slot="{ field }">
                <NumberInput v-model="field.value" @blur="field.onBlur" />
              </Field>
              <Field label="Certificate resolver" :field="form.field('certResolver')" v-slot="{ field }">
                <TextInput v-model="field.value" autocomplete="off" @blur="field.onBlur" />
              </Field>
            </div>
            <div class="grid gap-4 sm:grid-cols-2">
              <Field label="Entry points" :field="form.field('entryPoints')" v-slot="{ field }">
                <TagsInput v-model="field.value" placeholder="websecure" />
              </Field>
              <Field label="Private entry points" :field="form.field('privateEntryPoints')" v-slot="{ field }">
                <TagsInput v-model="field.value" />
              </Field>
            </div>
            <Field
              label="Host pattern"
              helper="For sites a target leaves unnamed; prod on a VPS names its own"
              :field="form.field('pattern')"
              v-slot="{ field }"
            >
              <TextInput
                v-model="field.value"
                autocomplete="off"
                placeholder="{site}-{product}.{environment}.preview.example"
                @blur="field.onBlur"
              />
            </Field>
            <!-- Recorded by enrollment and kit refresh, never typed: public sites' baseline hosts name it. -->
            <Field v-if="props.server?.ingress.publicAddress" label="Public address" is-read-only>
              <TextInput :model-value="props.server.ingress.publicAddress" autocomplete="off" />
            </Field>
            <div class="grid gap-4 sm:grid-cols-2">
              <Field label="Probe" :field="form.field('probe')" v-slot="{ field }">
                <TextInput v-model="field.value" autocomplete="off" placeholder="http://ingress:80" @blur="field.onBlur" />
              </Field>
              <Field label="Private probe" :field="form.field('privateProbe')" v-slot="{ field }">
                <TextInput v-model="field.value" autocomplete="off" @blur="field.onBlur" />
              </Field>
            </div>
          </fieldset>
          <Alert
            v-if="removeError || form.state.submitError"
            severity="danger"
            :description="removeError || failureReason(form.state.submitError)"
          />
        </ModalBody>
        <ModalFooter class="sm:justify-between">
          <DeleteConfirm v-if="server" label="Delete server" :question="`Delete ${server.name}?`" :on-confirm="remove" />
          <span v-else class="max-sm:hidden" />
          <span class="flex flex-col-reverse gap-2 sm:flex-row">
            <Button type="button" variant="outline" tone="neutral" @click="emit('update:open', false)">Cancel</Button>
            <Button type="submit" :is-loading="form.state.isSubmitting">{{ server ? "Save" : "Add server" }}</Button>
          </span>
        </ModalFooter>
      </form>
    </ModalContent>
  </Modal>
</template>
