# projetomultiUninter
def agendar_consulta(paciente_id, profissional_id, data):
    # Verifica se o profissional está disponível no dia/horário solicitado
    if not verificar_disponibilidade_profissional(profissional_id, data):
        return "Erro: Profissional não disponível"

    # Cria o registro da consulta
    consulta = Consulta(
        paciente_id=paciente_id,
        profissional_id=profissional_id,
        data=data
    )

    # Salva a consulta no banco
    consulta.save()

    return consulta
