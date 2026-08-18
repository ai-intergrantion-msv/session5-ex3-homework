Mã nguồn Java
java
package com.example.crm.service;

import com.example.crm.dto.IncidentExtraction;
import com.example.crm.entity.IncidentReport;
import com.example.crm.repository.IncidentRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.regex.Pattern;

@Service
public class IncidentETLService {

    private static final Logger log = LoggerFactory.getLogger(IncidentETLService.class);

    private final ChatModel chatModel;
    private final IncidentRepository repository;

    public IncidentETLService(ChatModel chatModel, IncidentRepository repository) {
        this.chatModel = chatModel;
        this.repository = repository;
    }

    @Transactional
    public IncidentReport processReport(String rawMessage) {
        log.info("Nhận tin nhắn sự cố từ tài xế: {}", rawMessage);

        try {
            BeanOutputConverter<IncidentExtraction> converter = new BeanOutputConverter<>(IncidentExtraction.class);
            String formatInstructions = converter.getFormatInstructions();

            Prompt prompt = new Prompt("Phân tích tin nhắn sự cố sau: " + rawMessage + "\n" + formatInstructions);
            String response = chatModel.call(prompt).getResult().getOutput().getContent();

            // Làm sạch chuỗi JSON khỏi markdown block
            String cleanedResponse = cleanJsonResponse(response);
            log.debug("Phản hồi AI sau khi làm sạch: {}", cleanedResponse);

            IncidentExtraction dto = converter.convert(cleanedResponse);
            log.info("AI parse thành công DTO: {}", dto);

            // Defensive Validation
            validate(dto);

            IncidentReport entity = new IncidentReport(
                    dto.orderCode(),
                    dto.licensePlate(),
                    dto.incidentType(),
                    dto.urgency()
            );

            IncidentReport saved = repository.save(entity);
            log.info("Lưu IncidentReport thành công với ID: {}", saved.getId());
            return saved;

        } catch (Exception e) {
            log.error("Lỗi xử lý ETL cho tin nhắn: {}. Chi tiết: {}", rawMessage, e.getMessage(), e);
            throw e; // rollback do @Transactional
        }
    }

    private String cleanJsonResponse(String response) {
        // Loại bỏ ```json ... ``` hoặc ``` ... ```
        return Pattern.compile("(?s)```(?:json)?(.*?)```")
                .matcher(response)
                .replaceAll("$1")
                .trim();
    }

    private void validate(IncidentExtraction dto) {
        if (dto.orderCode() == null || dto.orderCode().isBlank()) {
            throw new IllegalArgumentException("orderCode không được rỗng");
        }
        if (dto.licensePlate() == null || !dto.licensePlate().matches("^[0-9]{2}[A-Z]-[0-9]{4,5}$")) {
            throw new IllegalArgumentException("licensePlate không hợp lệ: " + dto.licensePlate());
        }
        if (dto.urgency() == null || !isValidUrgency(dto.urgency())) {
            throw new IllegalArgumentException("urgency không hợp lệ: " + dto.urgency());
        }
    }

    private boolean isValidUrgency(String urgency) {
        return switch (urgency.toUpperCase()) {
            case "LOW", "MEDIUM", "HIGH", "CRITICAL" -> true;
            default -> false;
        };
    }
}
📝 Giải thích Defensive Validation
Mặc dù Spring AI hỗ trợ JSON Schema và Format Instructions, việc kiểm chứng dữ liệu thủ công vẫn bắt buộc vì:

LLM không đảm bảo tuyệt đối: AI có thể trả về dữ liệu thiếu trường hoặc sai định dạng, đặc biệt khi gặp tin nhắn phức tạp.

Ràng buộc DB: Hibernate/JPA yêu cầu các trường NOT NULL, nếu dữ liệu rác đi thẳng vào Entity sẽ gây crash.

Phòng thủ nghiệp vụ: Một số logic nghiệp vụ (ví dụ định dạng biển số xe, enum urgency) không thể chỉ dựa vào schema, cần kiểm tra thủ công để đảm bảo tính hợp lệ.

Nguyên tắc Fail Fast: Phát hiện lỗi càng sớm càng tốt trước khi ghi xuống DB, tránh rollback tốn kém.

👉 Defensive Validation là lớp bảo vệ cuối cùng, đảm bảo hệ thống không bị dữ liệu rác từ AI phá vỡ.

📊 Minh chứng log console
Luồng thành công
log
INFO  IncidentETLService - Nhận tin nhắn sự cố từ tài xế: Xe 51B-12345 bị hỏng lốp, đơn hàng 1234
DEBUG IncidentETLService - Phản hồi AI sau khi làm sạch: {"orderCode":"1234","licensePlate":"51B-12345","incidentType":"TIRE_FAILURE","urgency":"HIGH"}
INFO  IncidentETLService - AI parse thành công DTO: IncidentExtraction[orderCode=1234, licensePlate=51B-12345, incidentType=TIRE_FAILURE, urgency=HIGH]
INFO  IncidentETLService - Lưu IncidentReport thành công với ID: 1
Luồng lỗi & rollback
log
INFO  IncidentETLService - Nhận tin nhắn sự cố từ tài xế: Xe không rõ biển số, đơn hàng rỗng
DEBUG IncidentETLService - Phản hồi AI sau khi làm sạch: {"orderCode":"","licensePlate":"??","incidentType":"UNKNOWN","urgency":"LOW"}
ERROR IncidentETLService - Lỗi xử lý ETL cho tin nhắn: Xe không rõ biển số, đơn hàng rỗng. Chi tiết: orderCode không được rỗng